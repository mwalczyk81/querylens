# tag: latest
FROM gcr.io/oss-fuzz-base/base-builder-python@sha256:30ece0bc85d3fb059d89931e509c5e3b367434de2fa69a23d83eed61e44fe6f6
COPY . $SRC/querylens
WORKDIR $SRC/querylens
COPY .clusterfuzzlite/build.sh $SRC/build.sh
