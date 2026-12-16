FROM gcr.io/oss-fuzz-base/base-builder-python@sha256:5867ba493a4b12fc96938a23633fdd347fe06693468abc5f16b5670afe358f3d
COPY . $SRC/lodestream
WORKDIR $SRC/lodestream
COPY .clusterfuzzlite/build.sh $SRC/
