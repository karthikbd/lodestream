FROM gcr.io/oss-fuzz-base/base-builder-python@sha256:135280f34fd139600eba70c005ac077991e70fee6e10f2dd546949c8ec1ef4aa
COPY . $SRC/lodestream
WORKDIR $SRC/lodestream
COPY .clusterfuzzlite/build.sh $SRC/
