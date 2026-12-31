# Stage 1: Create minimal JDK
FROM eclipse-temurin:27.0.1.1_4-jdk AS jdk_builder

# Hardcoding the required modules instead of using $(jdeps --multi-release BASE --print-module-deps --ignore-missing-deps /tmp/tracker-profiles.jar)
# Dependencies are unlikely to change, so this extra step is unnecessary for every build
#COPY --from=maven_builder /app/tracker-profiles-screenshots/target/tracker-profiles-screenshots-*.jar /tmp/tracker-profiles.jar
# BEGIN UBUNTU PACKAGES
RUN apt-get update && \
    apt-get install -yqq --no-install-recommends \
        binutils="2.46-3ubuntu2.2" \
    && \
    apt-get autoremove && \
    apt-get clean && \
    rm -rf /var/lib/apt/lists/*
# END UBUNTU PACKAGES
RUN jlink --compress=zip-9 \
        --no-header-files \
        --no-man-pages \
        --strip-debug \
        --add-modules java.base,java.compiler,java.desktop,java.instrument,java.management,java.naming,java.net.http,java.rmi,java.scripting,java.sql,jdk.httpserver,jdk.unsupported \
        --output "/opt/jdk" && \
    strip -p --strip-unneeded "/opt/jdk/lib/server/libjvm.so" && \
    { find /opt/jdk/bin -type f -exec strip -p --strip-unneeded {} \; || true; }

# Stage 2: Build the Java artefact
FROM maven:3.10.3 AS maven_base
FROM eclipse-temurin:27.0.1.1_4-jdk AS java_app_builder

# Extract Maven binary and libraries from official Maven image
COPY --from=maven_base /usr/share/maven /usr/share/maven
ENV M2_HOME="/usr/share/maven"
ENV MAVEN_HOME="/usr/share/maven"
ENV PATH="${M2_HOME}/bin:${PATH}"

# Set the working directory
WORKDIR /app

# Copy the pom.xml files and build dependencies (to cache them)
COPY pom.xml .
COPY tracker-profiles-screenshots/pom.xml ./tracker-profiles-screenshots/pom.xml
RUN mvn dependency:go-offline

# Copy source code and build the project, with dependencies cached
COPY tracker-profiles-screenshots/src ./tracker-profiles-screenshots/src
RUN mvn clean install

# Extract the SQLite native library from the JAR, so it is loaded from /app/native at runtime (see start.sh), rather than extracted to /tmp,
# which is mounted noexec in docs/docker-compose.example.yml
WORKDIR /app/native
RUN jar xf /app/tracker-profiles-screenshots/target/tracker-profiles-screenshots-*.jar "org/sqlite/native/Linux/$(uname -m)/libsqlitejdbc.so" && \
    mv "org/sqlite/native/Linux/$(uname -m)/libsqlitejdbc.so" libsqlitejdbc.so && \
    rm -rf org
WORKDIR /app

# Stage 3: Generate static AppCDS archive to reduce startup time and memory footprint
FROM eclipse-temurin:27.0.1.1_4-jdk AS appcds_builder
WORKDIR /app

COPY --from=jdk_builder /opt/jdk /opt/jdk
ENV JAVA_HOME="/opt/jdk"
ENV PATH="${JAVA_HOME}/bin:${PATH}"

COPY --from=java_app_builder /app/tracker-profiles-screenshots/target/tracker-profiles-screenshots-*.jar /app/tracker-profiles.jar

# Step 1: Collect the list of all classes loaded during a representative run
# -Xshare:off disables any existing archive so the class list reflects actual class-loading order
# java.awt.headless=true returns a HeadlessGraphicsEnvironment without connecting to an X11 display
# tracker-profiles.appcds-training=true starts the web UI (loading every tracker handler via TrackerHandlerFactory's reflection scan), then
# stops it and exits, rather than running forever
# DATABASE_PATH points to a throwaway database, so nothing is written to /app/data, and SECRET_KEY is a throwaway secret for it
RUN SECRET_KEY=appcds-training-secret \
    DATABASE_PATH=/tmp/appcds-training.db \
    java \
        -Djava.awt.headless=true \
        -Dtracker-profiles.appcds-training=true \
        -XX:+UnlockExperimentalVMOptions -XX:+UseCompactObjectHeaders \
        -Xshare:off \
        -XX:DumpLoadedClassList=/app/classes.lst \
        -jar /app/tracker-profiles.jar; \
    [ -f /app/classes.lst ] || touch /app/classes.lst

# Step 1b: Remove Log4j2 async classes from the class list
# AsyncLoggerContext and its siblings in the log4j/core/async package reference com.lmax.disruptor, which is an optional
# Log4j2 dependency only needed for async logging.
# Since async logging is not configured here, Disruptor is not on the classpath. Leaving these classes in causes CDS to
# fail its bytecode verification and.
RUN sed -i '/log4j.*[Aa]sync/d' /app/classes.lst

# Step 2: Dump the static AppCDS archive from the collected class list
# Classes that cannot be resolved or fail to initialise are silently excluded from the archive
# The same settings as step 1 ensure static initialisers that call Configuration.get() succeed
# The command exits with code 1 (Xshare:dump exits after creating the archive, before main runs); the fallback touch
# ensures a file always exists so the COPY in the runtime stage never fails \
# At runtime, -Xshare:auto silently ignores an empty or incompatible archive
RUN SECRET_KEY=appcds-training-secret \
    DATABASE_PATH=/tmp/appcds-training.db \
    java \
        -Djava.awt.headless=true \
        -Dtracker-profiles.appcds-training=true \
        -XX:+UnlockExperimentalVMOptions -XX:+UseCompactObjectHeaders \
        -Xshare:dump \
        -XX:SharedClassListFile=/app/classes.lst \
        -XX:SharedArchiveFile=/app/app.jsa \
        -jar /app/tracker-profiles.jar 2>/dev/null; \
    [ -f /app/app.jsa ] || touch /app/app.jsa

# Python virtual environment with zendriver, for the Cloudflare solver (see python/cloudflare_check.py)
# Built on the same base image as the runtime, so the virtual environment's interpreter link matches the runtime's python3
FROM debian:13.8-slim AS python_builder
# Install required applications using 'tracker-profiles/.github/scripts/update_dependency_versions.sh'
# - python3 (Python interpreter, matching the runtime's)
# - python3-venv (virtual environment for zendriver)
# BEGIN DEBIAN PACKAGES
RUN apt-get update && \
    apt-get install -yqq --no-install-recommends \
        python3="3.13.5-1" \
        python3-venv="3.13.5-1" \
    && \
    apt-get autoremove && \
    apt-get clean && \
    rm -rf /var/lib/apt/lists/*
# END DEBIAN PACKAGES
COPY ./python/requirements.txt /app/python/requirements.txt
COPY ./python/cloudflare_check.py /app/python/cloudflare_check.py
# The bytecode is compiled now, since the root file system is read-only when the container runs
RUN python3 -m venv /app/python/venv && \
    /app/python/venv/bin/pip install --no-cache-dir -r /app/python/requirements.txt && \
    /app/python/venv/bin/pip uninstall -yq pip && \
    /app/python/venv/bin/python -m compileall -q /app/python

# Runtime
FROM debian:13.8-slim AS runtime
# Set the working directory
WORKDIR /app

# Metadata
ARG BUILD_DATE="unknown"
ARG GIT_REVISION="unknown"
ARG VERSION="unknown"
LABEL org.opencontainers.image.authors="zodac <arouge110@msn.com>" \
      org.opencontainers.image.created="${BUILD_DATE}" \
      org.opencontainers.image.description="Docker-based tool used to log in to private trackers and take a screenshot of the user's profile page, including the option to hide sensitive information" \
      org.opencontainers.image.documentation="https://github.com/zodac/tracker-profiles/blob/master/README.md" \
      org.opencontainers.image.licenses="0BSD" \
      org.opencontainers.image.revision="${GIT_REVISION}" \
      org.opencontainers.image.source="https://github.com/zodac/tracker-profiles" \
      org.opencontainers.image.title="tracker-profiles" \
      org.opencontainers.image.url="https://hub.docker.com/repository/docker/zodac/tracker-profiles/general" \
      org.opencontainers.image.version="${VERSION}"

# Suppress 'dbind-WARNING' error logs
ENV NO_AT_BRIDGE=1

# Install required applications using 'tracker-profiles/.github/scripts/update_dependency_versions.sh'
# - ca-certificates (SSL)
# - chromium (web browser)
# - chromium-driver (chromedriver matching the web browser version)
# - fonts-arphic-ukai (Chinese fonts)
# - fonts-ipafont (Japanese fonts)
# - python3 (Cloudflare solver, using zendriver)
# - xvfb (virtual X11 display for browsers with a UI, which are shown in the web UI, so the host needs no display)
# BEGIN DEBIAN PACKAGES
RUN apt-get update && \
    apt-get install -yqq --no-install-recommends \
        ca-certificates="20250419+deb13u1" \
        chromium="156.0.8078.159-1~deb13u1" \
        chromium-driver="156.0.8078.159-1~deb13u1" \
        fonts-arphic-ukai="0.2.20080216.2-5" \
        fonts-ipafont="00303-23" \
        python3="3.13.5-1" \
        xvfb="2:21.1.16-1.3+deb13u4" \
    && \
    apt-get autoremove && \
    apt-get clean && \
    rm -rf /var/lib/apt/lists/*
# END DEBIAN PACKAGES

# Remove the variables that chromedriver adds to every web page, since websites use them to detect an automated browser
# The code is replaced by an empty block padded to the same length, so the rest of the binary is not moved
# The build fails if the code cannot be found, so a change to chromedriver that makes this ineffective is noticed
RUN grep -qa '{window\.cdc' /usr/bin/chromedriver && \
    perl -0777 -pi -e 's/\{window\.cdc.*?;\}/"{}" . (" " x (length($&) - 2))/seg' /usr/bin/chromedriver && \
    ! grep -qa '{window\.cdc' /usr/bin/chromedriver

# Copy Google Chrome extensions
COPY ./docker/browser_extensions/ublock_origin_lite_ddkjiahejlhfcafbddmgiahcphecmpfh_2026_2_22.crx /app/ublock_origin_lite.crx

# Copy scripts
COPY --chmod=755 ./docker/scripts/start.sh /app/start.sh

# Copy the Cloudflare solver (see CloudflareSolver), never writing bytecode since the root file system is read-only
COPY --from=python_builder /app/python /app/python
ENV PYTHONDONTWRITEBYTECODE=1

# Copy the SQLite native library (see start.sh)
COPY --from=java_app_builder /app/native/libsqlitejdbc.so /app/native/libsqlitejdbc.so

# Configure nonroot user
ARG PUID=1000
ARG PGID=1000
# Create user and group, and the directories for the web UI database (see DATABASE_PATH) and the screenshots (see OUTPUT_DIRECTORY_PARENT_PATH)
RUN groupadd -g ${PGID} nonroot && \
    useradd -l -u ${PUID} -g nonroot -d /tmp/chrome-home -m nonroot && \
    mkdir -p /app/data /app/screenshots && \
    chown -R nonroot:nonroot /tmp/chrome-home /app/data /app/screenshots
# Set environment and user
ENV HOME=/tmp/chrome-home
# hadolint ignore=DL3066
USER nonroot
VOLUME /tmp/chrome-home
# Web UI database (tracker credentials and saved settings), kept separate from the screenshots so it can be mounted or cleared on its own
VOLUME /app/data
# Screenshots, mounted to keep them on the host (an anonymous volume otherwise, as the root filesystem is read-only)
VOLUME /app/screenshots

# Copy JDK & JAR
COPY --from=jdk_builder /opt/jdk /opt/jdk
ENV JAVA_HOME="/opt/jdk"
ENV PATH="${JAVA_HOME}/bin:${PATH}"
COPY --from=java_app_builder /app/tracker-profiles-screenshots/target/tracker-profiles-screenshots-*.jar tracker-profiles.jar
COPY --from=appcds_builder /app/app.jsa app.jsa
# Copy JUL config so start.sh can pass it via -Djava.util.logging.config.file
# JUL re-reads this file after every LogManager.reset(), which Selenium triggers on each RemoteWebDriver creation
COPY --from=java_app_builder /app/tracker-profiles-screenshots/src/main/resources/logging.properties logging.properties

# Web UI (see WEB_UI_PORT)
EXPOSE 8080

# Start application
CMD ["/app/start.sh"]
# Debugging
#ENTRYPOINT ["tail", "-f", "/dev/null"]
