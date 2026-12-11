# Developer 下载入口与 IP 记录

本文覆盖 2026 年 12 月 11 日下载测试涉及的站点，以及官方 API、镜像和常见重定向。Mihomo 按连接主机名匹配域名，下面的 URL 路径可用于复测。客户端在规则模式下应让 `RULE-SET,developer,👨‍💻 Developer` 排在 UKApps、通用代理和兜底规则之前。[Mihomo 路由规则](https://wiki.metacubex.one/en/config/rules/)

## 下载 URL

| 站点 | 常用 URL 与对应主机 | 来源 |
| --- | --- | --- |
| Hugging Face | [MNIST 下载入口](https://huggingface.co/datasets/ylecun/mnist/tree/main/mnist)、[数据集 API](https://huggingface.co/api/datasets/ylecun/mnist)。文件访问可重定向至 `us.aws.cdn.hf.co`、`us.gcp.cdn.hf.co`、LFS 或 Xet，区域端点见下表。 | [下载文档](https://huggingface.co/docs/hub/datasets-downloading) · [端点元数据](https://huggingface.co/.well-known/meta.json) |
| pip / PyPI | [Requests 索引](https://pypi.org/simple/requests/)、[PyPI JSON](https://pypi.org/pypi/requests/json)、`files.pythonhosted.org/packages/…`、[TestPyPI](https://test.pypi.org/simple/)、[上传 API](https://upload.pypi.org/legacy/)。旧入口 `pypi.python.org` 会重定向到 `pypi.org`。 | [索引 API](https://docs.pypi.org/api/index-api/) · [上传 API](https://docs.pypi.org/api/upload/) |
| Conda 默认源 | [主频道](https://repo.anaconda.com/pkgs/main/)、[索引](https://repo.anaconda.com/pkgs/main/linux-64/current_repodata.json)、[Miniconda](https://repo.anaconda.com/miniconda/)。也覆盖旧入口 `repo.continuum.io`。 | [Anaconda 公共仓库](https://support.anaconda.com/hc/en-us/articles/50316745176339-How-to-Block-Access-to-Anaconda-Public-Repositories) |
| conda-forge / Bioconda | [conda-forge 频道](https://conda.anaconda.org/conda-forge/)、[Bioconda 频道](https://conda.anaconda.org/bioconda/)、[DIAMOND 包页面](https://anaconda.org/bioconda/diamond)。也覆盖 `conda-static.anaconda.org`、`api.anaconda.org` 及官方文档列出的 Anaconda S3 存储。 | [conda-forge](https://conda-forge.org/docs/user/introduction/) · [Bioconda](https://bioconda.github.io/) · [Anaconda 存储](https://continuumio-anaconda-platform.readthedocs-hosted.com/en/5.6.0/install/reqs.html) |
| Zenodo | [MNIST 记录](https://zenodo.org/records/10058130)、[文件 API](https://zenodo.org/api/records/10058130/files)、[Sandbox](https://sandbox.zenodo.org/)。 | [Zenodo REST API](https://developers.zenodo.org/) |
| PDB（RCSB / wwPDB / PDBj） | [4V88 mmCIF](https://files.rcsb.org/download/4v88.cif.gz)、[结构 API](https://data.rcsb.org/rest/v1/core/entry/4V88)、[BinaryCIF 示例](https://models.rcsb.org/4hhb.bcif.gz)、[wwPDB 文件](https://files.wwpdb.org/)、[PDBj 文件](https://files.pdbj.org/)、[历史快照](https://s3snapshots.rcsb.org/)。版本归档和 PDB 快照的专用 S3 主机也在规则中。 | [RCSB 下载服务](https://www.rcsb.org/docs/programmatic-access/file-download-services) · [wwPDB 归档](https://www.wwpdb.org/ftp/pdb-ftp-sites) |
| PDB（PDBe） | [4V88 mmCIF](https://www.ebi.ac.uk/pdbe/entry-files/download/4v88.cif.gz)、[批量下载](https://www.ebi.ac.uk/pdbe/download/api)、[PDB 归档](https://ftp.ebi.ac.uk/pub/databases/pdb/)。`pdbe.org` 和 `ebi.ac.uk` 会重定向到 `www.ebi.ac.uk`。 | [PDBe API](https://www.ebi.ac.uk/pdbe/pdbe-rest-api) · [PDBe 归档](https://www.ebi.ac.uk/pdbe/services/ftp-access) |
| PyTorch | [官方 wheel 索引](https://download.pytorch.org/whl/)、[torchvision CPU 索引](https://download.pytorch.org/whl/cpu/torchvision/)。部分 wheel 或 LibTorch 文件会重定向至 `download-r2.pytorch.org`。 | [安装命令](https://docs.pytorch.org/get-started/previous-versions/) · [下载重定向](https://dev-discuss.pytorch.org/t/heads-up-libtorch-downloads-now-redirect-to-download-r2-pytorch-org-by-default-use-curl-l/3395) |
| GitHub | [Flask 源码](https://github.com/pallets/flask)、[源码归档](https://codeload.github.com/pallets/flask/tar.gz/refs/heads/main)、[发布入口](https://github.com/pallets/flask/releases)。也覆盖 `raw.githubusercontent.com`、`release-assets.githubusercontent.com`、`objects.githubusercontent.com`、`ghcr.io` 与 GitHub Packages 的专用 Blob 主机。 | [GitHub Meta API](https://api.github.com/meta) |
| Docker Hub | [Alpine 镜像](https://hub.docker.com/_/alpine)、[Registry API](https://registry-1.docker.io/v2/)、`auth.docker.io`、`production.cloudfront.docker.com`。Cloudflare 域名和 Docker Hub 的 R2 bucket 也可命中。 | [Docker 域名列表](https://docs.docker.com/desktop/enterprise/allow-list/) · [R2 下载域名记录](https://github.com/docker/docs/issues/21960) |
| npm | [TypeScript 包元数据](https://registry.npmjs.org/typescript)、[包归档示例](https://registry.npmjs.org/typescript/-/typescript-5.9.3.tgz)、[Yarn Classic 镜像](https://registry.yarnpkg.com/typescript)。 | [npm registry](https://docs.npmjs.com/cli/v11/using-npm/registry/) · [Yarn Classic 配置](https://classic.yarnpkg.com/en/docs/cli/config) |
| CRAN | [云镜像索引](https://cloud.r-project.org/src/contrib/PACKAGES.gz)、[主站](https://cran.r-project.org/)、[历史归档站](https://cran-archive.r-project.org/)、[Posit 镜像](https://cran.rstudio.com/src/contrib/PACKAGES.gz)。官方镜像清单也列有第三方站点，部分与其他软件共享主机名。 | [CRAN 镜像目录](https://cran.r-project.org/mirrors.html) |
| UniProt | [完整数据集文件站](https://ftp.uniprot.org/pub/databases/uniprot/)、[REST API 示例](https://rest.uniprot.org/uniprotkb/P69905.fasta)、[官网](https://www.uniprot.org/)。 | [下载指南](https://www.uniprot.org/help/downloads) · [REST API 文档](https://www.uniprot.org/api-documentation) |

PDBe 的下载和 API 与其他 EMBL-EBI 服务共享 `www.ebi.ac.uk` 和 `ftp.ebi.ac.uk`。这两个主机上的所有请求都会随 Developer 出站。此次实测中 PDBe 从 UKApps 走英国节点，归入 Developer 后，速度取决于 Developer 选用的节点。

## 固定 IP 路由

[Developer.list](Developer.list) 加入 GitHub Meta API 发布的 6 个核心服务网段。各规则使用 `no-resolve`，已有的目的 IP 可匹配，域名连接仍可直接按域名命中。GitHub Meta API 还会列出其他地区的云端地址。Hugging Face 发布的 `cdnIps` 和其余共享 CDN 地址可用于排查，正式分流使用服务域名。[GitHub IP 说明](https://docs.github.com/en/authentication/keeping-your-account-and-data-secure/about-githubs-ip-addresses) · [GitHub Meta API](https://api.github.com/meta) · [Hugging Face IP 元数据](https://huggingface.co/.well-known/meta.json)

| IPv4 | IPv6 |
| --- | --- |
| `192.30.252.0/22`、`185.199.108.0/22`、`140.82.112.0/20`、`143.55.64.0/20` | `2a0a:a440::/29`、`2606:50c0::/32` |

## DNS 查询记录

2026-12-11 19:07–19:10（北京时间）通过 Google Public DNS 查询了 97 个主机的 A 和 AAAA 记录。这些地址会随 DNS 解析器、地区和 CDN 调度变化。表中的「—」表示此次没有该类型的记录。[Google Public DNS JSON API](https://developers.google.com/speed/public-dns/docs/doh/json)

### Hugging Face

| 主机 | CNAME 链 | IPv4（A） | IPv6（AAAA） |
| --- | --- | --- | --- |
| `huggingface.co` | — | `18.164.174.17`, `18.164.174.23`, `18.164.174.55`, `18.164.174.118` | `2600:9000:234c:e00:17:b174:6d00:93a1`, `2600:9000:234c:1800:17:b174:6d00:93a1`, `2600:9000:234c:4400:17:b174:6d00:93a1`, `2600:9000:234c:7a00:17:b174:6d00:93a1`, `2600:9000:234c:8600:17:b174:6d00:93a1`, `2600:9000:234c:aa00:17:b174:6d00:93a1`, `2600:9000:234c:b600:17:b174:6d00:93a1`, `2600:9000:234c:ba00:17:b174:6d00:93a1` |
| `us.aws.cdn.hf.co` | — | `16.144.186.109`, `44.230.207.163`, `44.233.64.198`, `44.235.6.101`, `44.240.85.92`, `44.254.202.93`, `52.10.73.139`, `52.35.108.102`, `52.88.162.194`, `54.68.202.150`, `54.149.107.212` | — |
| `us.gcp.cdn.hf.co` | — | `34.36.28.89` | — |
| `cdn-lfs-us-1.hf.co` | — | `18.164.174.19`, `18.164.174.52`, `18.164.174.97`, `18.164.174.98` | `2600:9000:24ba:1400:1:2bab:6e00:93a1`, `2600:9000:24ba:3200:1:2bab:6e00:93a1`, `2600:9000:24ba:4200:1:2bab:6e00:93a1`, `2600:9000:24ba:5e00:1:2bab:6e00:93a1`, `2600:9000:24ba:7000:1:2bab:6e00:93a1`, `2600:9000:24ba:c800:1:2bab:6e00:93a1`, `2600:9000:24ba:f400:1:2bab:6e00:93a1`, `2600:9000:24ba:f800:1:2bab:6e00:93a1` |
| `cdn-lfs-eu-1.hf.co` | — | `52.85.151.86`, `52.85.151.92`, `52.85.151.117`, `52.85.151.125` | `2600:9000:200c:800:b:d420:cac0:93a1`, `2600:9000:200c:c00:b:d420:cac0:93a1`, `2600:9000:200c:e00:b:d420:cac0:93a1`, `2600:9000:200c:2200:b:d420:cac0:93a1`, `2600:9000:200c:2c00:b:d420:cac0:93a1`, `2600:9000:200c:8800:b:d420:cac0:93a1`, `2600:9000:200c:9600:b:d420:cac0:93a1`, `2600:9000:200c:ee00:b:d420:cac0:93a1` |
| `cas-server.xethub.hf.co` | — | `18.233.221.241`, `34.199.103.37`, `34.231.131.119`, `34.234.193.240`, `44.218.91.97`, `52.3.194.21`, `52.23.86.5`, `184.198.125.26` | — |
| `cas-server.xethub-eu.hf.co` | — | `13.36.99.19`, `15.236.160.85`, `51.45.12.38` | — |
| `transfer.xethub.hf.co` | — | `18.173.121.35`, `18.173.121.48`, `18.173.121.87`, `18.173.121.113` | — |
| `transfer.xethub-eu.hf.co` | — | `216.137.39.73`, `216.137.39.81`, `216.137.39.95`, `216.137.39.110` | — |
| `cas-bridge.xethub.hf.co` | — | `3.168.86.41`, `3.168.86.62`, `3.168.86.69`, `3.168.86.92` | — |
| `datasets-server.huggingface.co` | — | `54.239.180.18`, `54.239.180.32`, `54.239.180.78`, `54.239.180.123` | — |
| `cdn-lfs.hf.co` | — | `3.168.132.25`, `3.168.132.48`, `3.168.132.51`, `3.168.132.99` | `2600:9000:280a:1000:5:3c3d:fdc0:93a1`, `2600:9000:280a:5000:5:3c3d:fdc0:93a1`, `2600:9000:280a:6600:5:3c3d:fdc0:93a1`, `2600:9000:280a:9600:5:3c3d:fdc0:93a1`, `2600:9000:280a:9e00:5:3c3d:fdc0:93a1`, `2600:9000:280a:b600:5:3c3d:fdc0:93a1`, `2600:9000:280a:dc00:5:3c3d:fdc0:93a1`, `2600:9000:280a:ec00:5:3c3d:fdc0:93a1` |
| `aws.cdn.hf.co` | — | `16.144.186.109`, `44.230.207.163`, `44.233.64.198`, `44.235.6.101`, `44.240.85.92`, `44.254.202.93`, `52.10.73.139`, `52.35.108.102`, `52.88.162.194`, `54.68.202.150`, `54.149.107.212` | — |
| `us-east-1.aws.cdn.hf.co` | — | `3.216.102.62`, `32.193.91.216`, `34.193.216.181`, `34.230.200.86`, `34.231.87.187`, `35.173.17.142`, `44.217.206.136`, `54.147.56.11`, `54.225.198.112`, `54.235.222.168`, `98.90.123.60`, `100.29.213.216`, `100.31.16.245`, `100.50.185.240`, `100.57.83.12`, `100.60.183.118` | — |
| `us-west-2.aws.cdn.hf.co` | — | `16.144.186.109`, `44.230.207.163`, `44.233.64.198`, `44.235.6.101`, `44.240.85.92`, `44.254.202.93`, `52.10.73.139`, `52.35.108.102`, `52.88.162.194`, `54.68.202.150`, `54.149.107.212` | — |
| `eu-west-3.aws.cdn.hf.co` | — | `13.36.122.243`, `13.36.183.231`, `13.37.0.65`, `13.37.65.55`, `13.39.143.25`, `13.39.241.58`, `15.188.18.57`, `15.188.188.74`, `15.224.112.252`, `15.236.34.207`, `15.236.78.196`, `15.236.85.177`, `15.236.128.155`, `15.236.197.3`, `15.237.164.118`, `35.180.143.28`, `35.181.67.163`, `35.181.165.132` | — |
| `ap-southeast-1.aws.cdn.hf.co` | — | `3.0.71.232`, `13.214.85.108`, `13.215.180.201`, `13.229.7.180`, `13.251.24.144`, `18.136.219.244`, `18.141.111.15`, `47.130.32.119`, `47.131.129.243`, `52.221.162.66`, `54.169.134.11`, `54.254.163.78` | — |
| `us-east1.us.gcp.cdn.hf.co` | — | `136.110.234.240` | — |
| `us-central1.us.gcp.cdn.hf.co` | — | `34.8.125.20` | — |
| `us-west4.us.gcp.cdn.hf.co` | — | `34.36.28.89` | — |
| `europe-west4.us.gcp.cdn.hf.co` | — | `34.117.89.69` | — |
| `asia-southeast1.us.gcp.cdn.hf.co` | — | `136.110.171.250` | — |
| `huggingface.com` | — | `99.84.215.66`, `99.84.215.78`, `99.84.215.117`, `99.84.215.118` | — |
| `huggingface.cn` | — | `13.249.74.16`, `13.249.74.25`, `13.249.74.55`, `13.249.74.66` | — |

### PyPI

| 主机 | CNAME 链 | IPv4（A） | IPv6（AAAA） |
| --- | --- | --- | --- |
| `pypi.org` | — | `151.101.0.223`, `151.101.64.223`, `151.101.128.223`, `151.101.192.223` | `2a04:4e42::223`, `2a04:4e42:200::223`, `2a04:4e42:400::223`, `2a04:4e42:600::223` |
| `files.pythonhosted.org` | `dualstack.python.map.fastly.net` | `151.101.0.223`, `151.101.64.223`, `151.101.128.223`, `151.101.192.223` | `2a04:4e42:3000::223` |
| `test.pypi.org` | `dualstack.python.map.fastly.net` | `167.82.48.223` | `2a04:4e42:3000::223` |
| `upload.pypi.org` | — | `3.21.140.91`, `3.150.186.238`, `77.113.153.56` | — |
| `pypi.python.org` | `dualstack.python.map.fastly.net` | `167.82.48.223` | `2a04:4e42:3000::223` |

### Conda / conda-forge / Bioconda

| 主机 | CNAME 链 | IPv4（A） | IPv6（AAAA） |
| --- | --- | --- | --- |
| `repo.anaconda.com` | — | `104.16.32.241`, `104.16.191.158` | `2606:4700::6810:20f1`, `2606:4700::6810:bf9e` |
| `conda.anaconda.org` | — | `104.19.144.37`, `104.19.145.37` | `2606:4700::6813:9025`, `2606:4700::6813:9125` |
| `conda-static.anaconda.org` | — | `104.19.144.37`, `104.19.145.37` | `2606:4700::6813:9025`, `2606:4700::6813:9125` |
| `anaconda.org` | — | `104.19.144.37`, `104.19.145.37` | `2606:4700::6813:9025`, `2606:4700::6813:9125` |
| `api.anaconda.org` | — | `104.19.144.37`, `104.19.145.37` | `2606:4700::6813:9025`, `2606:4700::6813:9125` |
| `repo.anaconda.cloud` | — | `104.18.36.244`, `172.64.151.12` | `2606:4700:4409::ac40:970c`, `2606:4700:440b::6812:24f4` |
| `pro.anaconda.cloud` | — | `104.18.36.244`, `172.64.151.12` | `2606:4700:4409::ac40:970c`, `2606:4700:440b::6812:24f4` |
| `repo.continuum.io` | — | `104.18.176.84`, `104.18.177.84` | `2606:4700::6812:b054`, `2606:4700::6812:b154` |
| `conda-forge.org` | — | `104.21.39.205`, `172.67.148.123` | `2606:4700:3035::ac43:947b`, `2606:4700:3037::6815:27cd` |
| `bioconda.github.io` | — | `185.199.108.153`, `185.199.109.153`, `185.199.110.153`, `185.199.111.153` | `2606:50c0:8000::153`, `2606:50c0:8001::153`, `2606:50c0:8002::153`, `2606:50c0:8003::153` |
| `conda.io` | — | `104.21.29.195`, `172.67.149.185` | `2606:4700:3030::ac43:95b9`, `2606:4700:3035::6815:1dc3` |
| `binstar-cio-packages-prod.s3.amazonaws.com` | `s3-1-w.amazonaws.com`, `s3-w.us-east-1.amazonaws.com` | `16.15.212.12`, `16.15.253.45`, `16.15.254.45`, `52.216.246.56`, `52.217.168.106`, `52.217.175.98`, `52.217.204.218`, `54.231.227.74` | — |
| `binstar-cio-packages-prod.s3.us-east-1.amazonaws.com` | `s3-r-w.us-east-1.amazonaws.com` | `16.15.191.71`, `16.15.253.152`, `16.15.253.176`, `16.182.106.26`, `52.216.37.234`, `52.216.38.154`, `52.216.44.82`, `52.217.202.74` | — |

### Zenodo

| 主机 | CNAME 链 | IPv4（A） | IPv6（AAAA） |
| --- | --- | --- | --- |
| `zenodo.org` | — | `137.138.121.78`, `188.185.40.132`, `188.185.42.113`, `188.185.45.63`, `188.185.47.192`, `188.185.51.60` | `2001:1458:d00:16::100:7f`, `2001:1458:d00:24::100:2f0`, `2001:1458:d00:24::100:360`, `2001:1458:d00:25::100:5c`, `2001:1458:d00:25::100:4dc`, `2001:1458:d00:61::100:8d` |
| `sandbox.zenodo.org` | `paas-apps-shard-1.cern.ch` | `188.185.42.119`, `188.185.46.121`, `188.185.48.40` | `2001:1458:d00:24::100:281`, `2001:1458:d00:25::100:1f8`, `2001:1458:d00:61::100:103` |
| `developers.zenodo.org` | `zenodo.github.io` | `185.199.108.153`, `185.199.109.153`, `185.199.110.153`, `185.199.111.153` | `2606:50c0:8000::153`, `2606:50c0:8001::153`, `2606:50c0:8002::153`, `2606:50c0:8003::153` |

### PDB（RCSB / wwPDB / PDBj）

| 主机 | CNAME 链 | IPv4（A） | IPv6（AAAA） |
| --- | --- | --- | --- |
| `www.rcsb.org` | `www1.rcsb.org`, `sierra.west.k8s.rcsb.org` | `132.249.213.18`, `132.249.213.19` | — |
| `files.rcsb.org` | `d3ulqbjnygbccw.cloudfront.net` | `52.84.20.13`, `52.84.20.16`, `52.84.20.90`, `52.84.20.116` | — |
| `files-versioned.rcsb.org` | `versioned-east.rcsb.org` | `128.6.158.50`, `128.6.158.51` | — |
| `models.rcsb.org` | — | `128.6.158.50` | — |
| `data.rcsb.org` | `yosemite.east.k8s.rcsb.org` | `128.6.158.50`, `128.6.158.51` | — |
| `search.rcsb.org` | `search-east.rcsb.org`, `search.east.k8s.rcsb.org` | `128.6.158.50`, `128.6.158.51` | — |
| `s3snapshots.rcsb.org` | — | `128.6.158.50`, `128.6.158.51`, `132.249.213.18`, `132.249.213.19` | — |
| `files.wwpdb.org` | `files.rcsb.org`, `d3ulqbjnygbccw.cloudfront.net` | `65.8.180.34`, `65.8.180.80`, `65.8.180.93`, `65.8.180.116` | — |
| `files-versioned.wwpdb.org` | `files-versioned.rcsb.org`, `versioned-east.rcsb.org` | `128.6.158.50`, `128.6.158.51` | — |
| `files.pdbj.org` | `files.pdbjpf2.pdbj.org`, `pdbjpf2.pdbj.org` | `202.223.247.164` | — |
| `files-versioned.pdbj.org` | `files-versioned.pdbjpf2.pdbj.org` | `202.223.247.165` | — |
| `snapshots.pdbj.org` | `snapshots.pdbjpf2.pdbj.org` | `202.223.247.166` | — |
| `pdbsnapshots.s3.amazonaws.com` | `s3-us-west-2-w.amazonaws.com` | `3.5.81.213`, `3.5.84.231`, `16.15.32.68`, `16.15.35.182`, `16.15.36.135`, `16.15.45.236`, `52.92.136.217`, `52.218.236.75` | — |
| `pdbsnapshots.s3.us-west-2.amazonaws.com` | `s3-r-w.us-west-2.amazonaws.com` | `16.15.42.178`, `16.15.45.58`, `52.92.132.226`, `52.92.194.162`, `52.92.197.66`, `52.92.212.146`, `52.92.242.226`, `52.218.180.241` | — |

### PDB（PDBe）

| 主机 | CNAME 链 | IPv4（A） | IPv6（AAAA） |
| --- | --- | --- | --- |
| `www.ebi.ac.uk` | `www.g.ebi.ac.uk` | `193.62.192.80` | — |
| `ftp.ebi.ac.uk` | `hl-xfer-public.ebi.ac.uk` | `193.62.193.165` | — |
| `pdbe.org` | — | `193.62.193.83` | — |
| `ebi.ac.uk` | — | `193.62.192.80` | — |

### PyTorch

| 主机 | CNAME 链 | IPv4（A） | IPv6（AAAA） |
| --- | --- | --- | --- |
| `pytorch.org` | — | `23.185.0.2` | `2620:12a:8000::2`, `2620:12a:8001::2` |
| `download.pytorch.org` | `d21usjoq99fcb9.cloudfront.net` | `99.84.215.59`, `99.84.215.76`, `99.84.215.85`, `99.84.215.89` | `2600:9000:201e:1200:d:607e:4540:93a1`, `2600:9000:201e:1400:d:607e:4540:93a1`, `2600:9000:201e:2000:d:607e:4540:93a1`, `2600:9000:201e:2200:d:607e:4540:93a1`, `2600:9000:201e:6a00:d:607e:4540:93a1`, `2600:9000:201e:8400:d:607e:4540:93a1`, `2600:9000:201e:ac00:d:607e:4540:93a1`, `2600:9000:201e:c000:d:607e:4540:93a1` |
| `download-r2.pytorch.org` | `download-r2.pytorch.org.cdn.cloudflare.net` | `104.18.8.52`, `104.18.9.52` | `2606:4700::6812:834`, `2606:4700::6812:934` |
| `docs.pytorch.org` | `docs.pytorch.org.cdn.cloudflare.net` | `104.18.8.52`, `104.18.9.52` | `2606:4700::6812:834`, `2606:4700::6812:934` |

### GitHub

| 主机 | CNAME 链 | IPv4（A） | IPv6（AAAA） |
| --- | --- | --- | --- |
| `github.com` | — | `4.236.95.112` | — |
| `api.github.com` | — | `172.182.252.137` | — |
| `codeload.github.com` | — | `20.169.109.161` | — |
| `ssh.github.com` | — | `172.182.252.135` | — |
| `raw.githubusercontent.com` | — | `185.199.108.133`, `185.199.109.133`, `185.199.110.133`, `185.199.111.133` | `2606:50c0:8000::154`, `2606:50c0:8001::154`, `2606:50c0:8002::154`, `2606:50c0:8003::154` |
| `release-assets.githubusercontent.com` | — | `185.199.108.133`, `185.199.109.133`, `185.199.110.133`, `185.199.111.133` | — |
| `objects.githubusercontent.com` | — | `185.199.108.133`, `185.199.109.133`, `185.199.110.133`, `185.199.111.133` | — |
| `media.githubusercontent.com` | — | `185.199.108.133`, `185.199.109.133`, `185.199.110.133`, `185.199.111.133` | `2606:50c0:8000::154`, `2606:50c0:8001::154`, `2606:50c0:8002::154`, `2606:50c0:8003::154` |
| `ghcr.io` | — | `172.182.252.136` | — |
| `npm.pkg.github.com` | `pkg.github.com` | `172.182.252.136` | — |
| `mavenregistryv2prod.blob.core.windows.net` | `blob.blz22prdstr20a.store.core.windows.net` | `20.60.128.68` | — |
| `npmregistryv2prod.blob.core.windows.net` | `blob.blz21prdstr15a.store.core.windows.net` | `20.60.7.132` | — |
| `nugetregistryv2prod.blob.core.windows.net` | `blob.bl5prdstrz27a.store.core.windows.net`, `blob.bl5prdstrz27a.trafficmanager.net` | `57.150.133.129`, `57.150.223.161`, `135.130.13.193` | — |
| `rubygemsregistryv2prod.blob.core.windows.net` | `blob.iad01prdstrz14a.store.core.windows.net`, `blob.iad01prdstrz14a.trafficmanager.net` | `20.209.52.65`, `20.209.74.225`, `20.209.75.97` | — |

### Docker Hub

| 主机 | CNAME 链 | IPv4（A） | IPv6（AAAA） |
| --- | --- | --- | --- |
| `hub.docker.com` | `hub.docker.com.cdn.cloudflare.net` | `104.18.43.187`, `172.64.144.69` | `2606:4700:4403::ac40:9045`, `2a06:98c1:3108::6812:2bbb` |
| `auth.docker.io` | `auth.docker.io.cdn.cloudflare.net` | `104.18.43.178`, `172.64.144.78` | `2606:4700:4403::ac40:904e`, `2a06:98c1:3104::6812:2bb2` |
| `registry-1.docker.io` | — | `3.214.189.82`, `34.197.103.43`, `35.174.58.52`, `52.200.229.84`, `52.203.5.176`, `54.84.91.205`, `54.236.130.140`, `98.90.149.73` | `2600:1f18:2148:bc00:10e1:624c:6be5:42b1`, `2600:1f18:2148:bc00:5c9e:6c3a:3173:78c4`, `2600:1f18:2148:bc00:7395:f85f:8f61:53c4`, `2600:1f18:2148:bc00:9830:7c6a:fe6:72c0`, `2600:1f18:2148:bc01:9916:7579:48c1:3ec7`, `2600:1f18:2148:bc01:ce35:d385:a693:e8d9`, `2600:1f18:2148:bc02:8ed8:3b8d:deda:4eda`, `2600:1f18:2148:bc02:9681:787e:6f96:3f3` |
| `production.cloudfront.docker.com` | `d3ipk8a4rcghwr.cloudfront.net` | `65.8.54.48`, `65.8.54.85`, `65.8.54.88`, `65.8.54.125` | `2600:9000:211f:a00:9:4855:aac0:93a1`, `2600:9000:211f:e00:9:4855:aac0:93a1`, `2600:9000:211f:1000:9:4855:aac0:93a1`, `2600:9000:211f:4e00:9:4855:aac0:93a1`, `2600:9000:211f:9600:9:4855:aac0:93a1`, `2600:9000:211f:a000:9:4855:aac0:93a1`, `2600:9000:211f:b800:9:4855:aac0:93a1`, `2600:9000:211f:fe00:9:4855:aac0:93a1` |
| `production.cloudflare.docker.com` | — | `104.16.97.215`, `104.16.98.215`, `104.16.99.215`, `104.16.100.215`, `104.16.101.215` | `2606:4700::6810:61d7`, `2606:4700::6810:62d7`, `2606:4700::6810:63d7`, `2606:4700::6810:64d7`, `2606:4700::6810:65d7` |
| `docker-images-prod.6aa30f8b08e16409b46e0173d6de2f56.r2.cloudflarestorage.com` | — | `172.64.66.1`, `172.64.190.1` | `2606:4700:113::1`, `2606:4700:2ff9::1` |

### npm

| 主机 | CNAME 链 | IPv4（A） | IPv6（AAAA） |
| --- | --- | --- | --- |
| `registry.npmjs.org` | — | `104.16.0.34`, `104.16.1.34`, `104.16.2.34`, `104.16.3.34`, `104.16.4.34`, `104.16.5.34`, `104.16.6.34`, `104.16.7.34`, `104.16.8.34`, `104.16.9.34`, `104.16.10.34`, `104.16.11.34` | `2606:4700::6810:22`, `2606:4700::6810:122`, `2606:4700::6810:222`, `2606:4700::6810:322`, `2606:4700::6810:422`, `2606:4700::6810:522`, `2606:4700::6810:622`, `2606:4700::6810:722`, `2606:4700::6810:822`, `2606:4700::6810:922`, `2606:4700::6810:a22`, `2606:4700::6810:b22` |
| `www.npmjs.com` | — | `104.17.134.117`, `104.17.135.117` | `2606:4700::6811:8675`, `2606:4700::6811:8775` |
| `registry.yarnpkg.com` | `yarn.npmjs.org` | `104.16.0.34`, `104.16.1.34`, `104.16.2.34`, `104.16.3.34`, `104.16.4.34`, `104.16.5.34`, `104.16.6.34`, `104.16.7.34`, `104.16.8.34`, `104.16.9.34`, `104.16.10.34`, `104.16.11.34` | `2606:4700::6810:22`, `2606:4700::6810:122`, `2606:4700::6810:222`, `2606:4700::6810:322`, `2606:4700::6810:422`, `2606:4700::6810:522`, `2606:4700::6810:622`, `2606:4700::6810:722`, `2606:4700::6810:822`, `2606:4700::6810:922`, `2606:4700::6810:a22`, `2606:4700::6810:b22` |

### CRAN

| 主机 | CNAME 链 | IPv4（A） | IPv6（AAAA） |
| --- | --- | --- | --- |
| `cloud.r-project.org` | `d3caqzu56oq2n9.cloudfront.net` | `108.138.246.28`, `108.138.246.74`, `108.138.246.94`, `108.138.246.109` | `2600:9000:265c:2200:6:c2d3:f940:93a1`, `2600:9000:265c:2a00:6:c2d3:f940:93a1`, `2600:9000:265c:3a00:6:c2d3:f940:93a1`, `2600:9000:265c:4400:6:c2d3:f940:93a1`, `2600:9000:265c:6600:6:c2d3:f940:93a1`, `2600:9000:265c:8200:6:c2d3:f940:93a1`, `2600:9000:265c:8e00:6:c2d3:f940:93a1`, `2600:9000:265c:a400:6:c2d3:f940:93a1` |
| `cran.r-project.org` | `cran.wu-wien.ac.at` | `137.208.57.37` | — |
| `cran-archive.r-project.org` | `cran.wu-wien.ac.at` | `137.208.57.37` | — |
| `cran.rstudio.com` | — | `3.163.125.13`, `3.163.125.36`, `3.163.125.49`, `3.163.125.119` | `2600:9000:265c:1400:6:c2d3:f940:93a1`, `2600:9000:265c:2000:6:c2d3:f940:93a1`, `2600:9000:265c:7c00:6:c2d3:f940:93a1`, `2600:9000:265c:ae00:6:c2d3:f940:93a1`, `2600:9000:265c:ca00:6:c2d3:f940:93a1`, `2600:9000:265c:ce00:6:c2d3:f940:93a1`, `2600:9000:265c:f000:6:c2d3:f940:93a1`, `2600:9000:265c:f200:6:c2d3:f940:93a1` |

### UniProt

| 主机 | CNAME 链 | IPv4（A） | IPv6（AAAA） |
| --- | --- | --- | --- |
| `www.uniprot.org` | — | `193.62.193.81` | — |
| `rest.uniprot.org` | — | `193.62.193.81` | — |
| `ftp.uniprot.org` | — | `128.175.240.195` | — |
