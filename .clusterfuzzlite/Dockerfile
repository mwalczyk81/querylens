# tag: latest
FROM gcr.io/oss-fuzz-base/base-builder-python@sha256:6c53ab0a60763cad8ef18ffa800ec052d5418c0321cd7e851ca8e86358bff3b6
COPY . $SRC/querylens
WORKDIR $SRC/querylens
COPY .clusterfuzzlite/build.sh $SRC/build.sh
