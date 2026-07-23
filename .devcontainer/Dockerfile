FROM ghcr.io/rocker-org/devcontainer/tidyverse:4.5

# Only packages the tidyverse image doesn't already provide.
RUN R -q -e 'install.packages(c("palmerpenguins", "here"))'
