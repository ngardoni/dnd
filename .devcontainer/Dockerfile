FROM mcr.microsoft.com/devcontainers/base:bookworm
RUN sudo apt -y update && sudo apt -y upgrade && sudo apt install -y texlive-full pandoc
RUN git clone https://github.com/rpgtex/DND-5e-LaTeX-Template.git "$(kpsewhich -var-value TEXMFHOME)/tex/latex/dnd" && mktexlsr
