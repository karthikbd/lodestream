FROM gcr.io/oss-fuzz-base/base-builder-python@sha256:be0166607ec9ef59ed41f4e5d6f47be3eba59ff26660f13881c39058bcaf680b
COPY . $SRC/lodestream
WORKDIR $SRC/lodestream
COPY .clusterfuzzlite/build.sh $SRC/
