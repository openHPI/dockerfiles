FROM openhpi/docker_exec_phusion
LABEL org.opencontainers.image.vendor='openHPI Team'
LABEL org.opencontainers.image.authors='openhpi-info@hpi.de'
LABEL org.opencontainers.image.title='R 4.0 execution environment for CodeOcean'
LABEL org.opencontainers.image.description='This image provides a R 4.x environment with custom libraries from Berry.'
LABEL org.opencontainers.image.url='https://github.com/openHPI/dockerfiles'
LABEL run_command='Rscript -e "options(warn=1); source('%{filename}', echo=TRUE)"'
LABEL test_command='Rscript %{filename}'

# Get target architecture from Docker buildx
ARG TARGETARCH

# Install latest R version 4.x.y
RUN apt-key adv --keyserver keyserver.ubuntu.com --recv-keys E298A3A825C0D65DFD57CBB651716619E084DAB9 && \
      add-apt-repository -y "deb https://cloud.r-project.org/bin/linux/ubuntu $(lsb_release -cs)-cran40/"  --no-update

RUN install_clean r-base build-essential libcurl4-openssl-dev libssl-dev libuv1-dev libpoppler-cpp-dev poppler-data libjpeg-dev libz-dev

# Posit Package Manager serves precompiled Ubuntu 24.04 (noble) binaries
ARG PPM_REPO=https://packagemanager.posit.co/cran/__linux__/noble/latest

# Add custom CRAN packages
RUN Rscript -e 'options(HTTPUserAgent = sprintf("R/%s R (%s)", getRversion(), paste(getRversion(), R.version$platform, R.version$arch, R.version$os))); \
    pkgs <- c("zoo", "testthat", "checkmate", "pdftools", "base64enc", "remotes"); \
    install.packages(pkgs, repos = Sys.getenv("PPM_REPO", "'"$PPM_REPO"'")); \
    missing <- pkgs[!vapply(pkgs, requireNamespace, logical(1), quietly = TRUE)]; \
    if (length(missing)) stop("Failed to install: ", paste(missing, collapse = ", "))'

# Add custom github packages (their CRAN dependencies also come as binaries)
RUN Rscript -e 'options(repos = c(CRAN = "'"$PPM_REPO"'"), \
      HTTPUserAgent = sprintf("R/%s R (%s)", getRversion(), paste(getRversion(), R.version$platform, R.version$arch, R.version$os))); \
    remotes::install_github(c("brry/berryFunctions", "openHPI/codeoceanR")); \
    pkgs <- c("berryFunctions", "codeoceanR"); \
    missing <- pkgs[!vapply(pkgs, requireNamespace, logical(1), quietly = TRUE)]; \
    if (length(missing)) stop("Failed to install: ", paste(missing, collapse = ", "))'

# Adjust Path variables
ENV PAGER=/usr/bin/cat
