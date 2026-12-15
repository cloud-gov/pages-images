# adapted from
# https://github.com/zaproxy/zaproxy/blob/main/docker/Dockerfile-bare
# https://github.com/adoptium/containers/blob/main/11/jre/ubuntu/jammy/Dockerfile
ARG base_image

FROM ${base_image}

# Set to skip prompt during USG audit
ENV DEBIAN_FRONTEND=noninteractive

# Default to UTF-8 file.encoding (maybe duplicating above)
ENV LANG='en_US.UTF-8' LANGUAGE='en_US:en' LC_ALL='en_US.UTF-8'

RUN apt-get update && apt-get install -q -y --fix-missing \
    wget \
    curl \
    openjdk-17-jdk \
    xmlstarlet \
    unzip && \
    rm -rf /var/lib/apt/lists/*

WORKDIR /zap

# Download and expand the latest stable release
RUN wget -qO- https://raw.githubusercontent.com/zaproxy/zap-admin/master/ZapVersions.xml | xmlstarlet sel -t -v //url |grep -i Linux | wget --content-disposition -i - -O - | tar zxv && \
    mv ZAP*/* . && \
    rm -R ZAP*

# Update add-ons
# RUN ./zap.sh -cmd -silent -addonupdate
# Copy them to installation directory
# RUN cp /root/.ZAP/plugin/*.zap plugin/ || :

RUN echo "zap2docker-bare" > /zap/container

RUN useradd --uid=1000 --home-dir=/home/zap --shell=/bin/bash zap
RUN chown -R 1000:1000 /zap
COPY --link --chown=1000:1000 policies /home/zap/.ZAP/policies/
RUN usermod --shell /bin/false zap

ENV PATH=$JAVA_HOME/bin:/zap/:$PATH
ENV ZAP_PATH=/zap/zap.sh
ENV HOME=/home/zap/
ENV ZAP_PORT=8080

HEALTHCHECK CMD curl --silent --output /dev/null --fail http://localhost:$ZAP_PORT/ || exit 1
