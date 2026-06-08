FROM ubuntu:24.04

ADD preset.json /usr/share

RUN apt-get -y update && apt-get -y install build-essential ccache cmake clangd clang clang-tidy clang-format git ninja-build gdb
USER ubuntu
