# tag: latest
FROM gcr.io/oss-fuzz-base/base-builder-python@sha256:082662bb4b0e1e1335bf1856ee2cfeee2198b1bf6f9314b534495f535f354726
COPY . $SRC/querylens
WORKDIR $SRC/querylens
COPY .clusterfuzzlite/build.sh $SRC/build.sh
