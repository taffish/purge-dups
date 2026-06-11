ARG PURGE_DUPS_VERSION=1.2.6
ARG PURGE_DUPS_TAG=v1.2.6
ARG PURGE_DUPS_GIT_COMMIT=e2a94b67a5f363088486d31686fbed8ac602530a
ARG DEBIAN_MIRROR=http://deb.debian.org/debian
ARG DEBIAN_SECURITY_MIRROR=http://deb.debian.org/debian-security

FROM debian:12-slim AS builder

ARG PURGE_DUPS_VERSION
ARG PURGE_DUPS_TAG
ARG PURGE_DUPS_GIT_COMMIT
ARG DEBIAN_MIRROR
ARG DEBIAN_SECURITY_MIRROR

ENV DEBIAN_FRONTEND=noninteractive

RUN set -eux; \
    sed -i \
      -e "s|http://deb.debian.org/debian-security|${DEBIAN_SECURITY_MIRROR}|g" \
      -e "s|http://deb.debian.org/debian|${DEBIAN_MIRROR}|g" \
      /etc/apt/sources.list.d/debian.sources; \
    for attempt in 1 2 3 4 5 6; do \
      if apt-get -o Acquire::Retries=3 update \
       && apt-get -o Acquire::Retries=3 install -y --no-install-recommends \
            build-essential \
            ca-certificates \
            git \
            python3 \
            zlib1g-dev; then \
        break; \
      fi; \
      if [ "$attempt" = "6" ]; then exit 1; fi; \
      apt-get clean; \
      rm -rf /var/lib/apt/lists/*; \
      sleep 5; \
    done; \
    rm -rf /var/lib/apt/lists/*

WORKDIR /tmp/build/purge-dups

RUN set -eux; \
    git -c advice.detachedHead=false clone \
      --depth 1 \
      --branch "${PURGE_DUPS_TAG}" \
      https://github.com/dfguan/purge_dups.git \
      .; \
    test "$(git rev-parse HEAD)" = "${PURGE_DUPS_GIT_COMMIT}"; \
    make -C src -f makefile; \
    mkdir -p \
      /opt/purge-dups/bin \
      /opt/purge-dups/share/doc/purge-dups \
      /opt/purge-dups/share/licenses/purge-dups \
      /opt/purge-dups/share/scripts \
      /opt/purge-dups/share/source-metadata; \
    install -m 0755 bin/calcuts /opt/purge-dups/bin/calcuts; \
    install -m 0755 bin/get_seqs /opt/purge-dups/bin/get_seqs; \
    install -m 0755 bin/ngscstat /opt/purge-dups/bin/ngscstat; \
    install -m 0755 bin/pbcstat /opt/purge-dups/bin/pbcstat; \
    install -m 0755 bin/purge_dups /opt/purge-dups/bin/purge_dups; \
    install -m 0755 bin/split_fa /opt/purge-dups/bin/split_fa; \
    install -m 0755 scripts/pd_config.py /opt/purge-dups/bin/pd_config.py; \
    cp -a scripts/. /opt/purge-dups/share/scripts/; \
    install -m 0644 LICENSE /opt/purge-dups/share/licenses/purge-dups/LICENSE; \
    install -m 0644 README.md /opt/purge-dups/share/doc/purge-dups/README.md; \
    install -m 0644 purge_dupspipeline.png /opt/purge-dups/share/doc/purge-dups/purge_dupspipeline.png; \
    printf '%s\n' \
      "upstream=https://github.com/dfguan/purge_dups" \
      "tag=${PURGE_DUPS_TAG}" \
      "commit=${PURGE_DUPS_GIT_COMMIT}" \
      "package_version=${PURGE_DUPS_VERSION}" \
      "runtime_version_macro=1.2.5" \
      > /opt/purge-dups/share/source-metadata/build.txt; \
    strip \
      /opt/purge-dups/bin/calcuts \
      /opt/purge-dups/bin/get_seqs \
      /opt/purge-dups/bin/ngscstat \
      /opt/purge-dups/bin/pbcstat \
      /opt/purge-dups/bin/purge_dups \
      /opt/purge-dups/bin/split_fa

RUN set -eux; \
    export PATH=/opt/purge-dups/bin:$PATH; \
    purge_dups -h 2>&1 | grep -F "Program: purge_dups" >/dev/null; \
    purge_dups -h 2>&1 | grep -F "Version: 1.2.5" >/dev/null; \
    split_fa -h 2>&1 | grep -F "Usage: split_fa" >/dev/null; \
    pbcstat -h 2>&1 | grep -F "Usage: aa_pb" >/dev/null; \
    calcuts -h 2>&1 | grep -F "Usage: calcuts" >/dev/null; \
    get_seqs -h 2>&1 | grep -F "Usage: get_seqs" >/dev/null; \
    ngscstat -h 2>&1 | grep -F "Usage: ngscstat" >/dev/null; \
    pd_config.py --help 2>&1 | grep -F "generate a configuration file in json format" >/dev/null

FROM debian:12-slim

ARG DEBIAN_MIRROR
ARG DEBIAN_SECURITY_MIRROR

ENV DEBIAN_FRONTEND=noninteractive

RUN set -eux; \
    sed -i \
      -e "s|http://deb.debian.org/debian-security|${DEBIAN_SECURITY_MIRROR}|g" \
      -e "s|http://deb.debian.org/debian|${DEBIAN_MIRROR}|g" \
      /etc/apt/sources.list.d/debian.sources; \
    for attempt in 1 2 3 4 5 6; do \
      if apt-get -o Acquire::Retries=3 update \
       && apt-get -o Acquire::Retries=3 install -y --no-install-recommends \
            bash \
            gzip \
            libgcc-s1 \
            mawk \
            python3 \
            zlib1g; then \
        break; \
      fi; \
      if [ "$attempt" = "6" ]; then exit 1; fi; \
      apt-get clean; \
      rm -rf /var/lib/apt/lists/*; \
      sleep 5; \
    done; \
    rm -rf /var/lib/apt/lists/*

COPY --from=builder /opt/purge-dups /opt/purge-dups

ENV PATH=/opt/purge-dups/bin:$PATH

RUN set -eux; \
    purge_dups -h 2>&1 | grep -F "Program: purge_dups" >/dev/null; \
    purge_dups -h 2>&1 | grep -F "Version: 1.2.5" >/dev/null; \
    purge_dups -h 2>&1 | grep -F "Usage: purge_dups" >/dev/null; \
    for cmd in split_fa pbcstat calcuts get_seqs ngscstat; do \
      "$cmd" -h 2>&1 | grep -F "Usage:" >/dev/null; \
    done; \
    pd_config.py --help 2>&1 | grep -F "generate a configuration file in json format" >/dev/null; \
    ldd "$(command -v purge_dups)" | grep -F "libz" >/dev/null; \
    test -s /opt/purge-dups/share/doc/purge-dups/README.md; \
    test -s /opt/purge-dups/share/licenses/purge-dups/LICENSE

RUN set -eux; \
    tmp="$(mktemp -d)"; \
    cd "$tmp"; \
    printf ">ctg1\nAAAACCCCGGGGTTTTAAAACCCC\n>ctg2\nAAAAGGGGCCCCAAAAGGGGCCCC\n" > asm.fa; \
    split_fa asm.fa > asm.split.fa; \
    grep -F ">ctg1:1-24" asm.split.fa >/dev/null; \
    printf "read1\t24\t0\t24\t+\tctg1\t24\t0\t24\t24\t24\t60\nread2\t24\t0\t24\t+\tctg2\t24\t0\t24\t24\t24\t60\n" > reads.paf; \
    pbcstat reads.paf >/dev/null 2>&1; \
    test -s PB.stat; \
    test -s PB.base.cov; \
    grep -F ">ctg1" PB.base.cov >/dev/null; \
    printf "1\t1\n2\t20\n3\t15\n4\t3\n" > stat.in; \
    calcuts -l 1 -m 2 -u 5 stat.in > cutoffs; \
    awk "NR==1 && \$1==1 && \$6==5 {ok=1} END{exit ok?0:1}" cutoffs; \
    purge_dups -T cutoffs -c PB.base.cov reads.paf > dups.bed 2> purge.log; \
    grep -F "[M::main] finish sorting" purge.log >/dev/null; \
    grep -F "JUNK" dups.bed >/dev/null; \
    get_seqs -p out dups.bed asm.fa; \
    test -s out.hap.fa; \
    grep -F ">hap_ctg1 JUNK" out.hap.fa >/dev/null; \
    cd /; \
    rm -rf "$tmp"

WORKDIR /root

ENV TAFFISH_ENV=TAFFISH
ENV TAFFISH_NAME=purge-dups
