FROM ghcr.io/jqlang/jq@sha256:b9c68867e5766576263a222e91db3de422d802069c7af70440e667a95344e486

FROM ghcr.io/osscontainertools/kaniko:debug@sha256:7530b84d61662a85932d563bfc100cfa81918ec50d3ec6c779b87c30caa660df

# `jq` will be used in the workspace-job.sh
COPY --from=0 /jq /busybox/jq
COPY workspace-job.sh /workspace-job.sh

ENTRYPOINT ["/bin/sh", "-c"]
CMD ["/workspace-job.sh"]
