# tag: latest
FROM gcr.io/oss-fuzz-base/base-builder-python@sha256:0a99205a0f4be030a6fe64ac4f698156cd34a61f763acb195f9f410dfe254cff
COPY . $SRC/querylens
WORKDIR $SRC/querylens
COPY .clusterfuzzlite/build.sh $SRC/build.sh
