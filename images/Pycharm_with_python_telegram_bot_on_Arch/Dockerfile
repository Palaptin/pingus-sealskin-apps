
FROM lscr.io/linuxserver/webtop:arch-xfce

LABEL maintainer="Pingus"
LABEL description="Arch XFCE Desktop with Selkies and PyCharm Community Edition"

ENV TITLE="PyCharm Community - Arch XFCE"
ENV LANG=de_DE.UTF-8
ENV LANGUAGE=de_DE:de
ENV LC_ALL=de_DE.UTF-8

# --------------------------------------------------
# System packages
# --------------------------------------------------

RUN pacman -Syu --noconfirm && \
    pacman -S --needed --noconfirm \
        base-devel \
        git \
        vi \
        unzip \
        webkit2gtk-4.1 \
        go \
        geany \
        mypy \
        pycharm-community-edition \
        python-black \
        python-pip \
        python-yaml \
        python-mysqlclient \
        python-pytz \
        python-aiohttp \
        htop \
        firefox \
    && pacman -Scc --noconfirm

# --------------------------------------------------
# German locale
# --------------------------------------------------

RUN grep -qxF 'de_DE.UTF-8 UTF-8' /etc/locale.gen || \
    echo 'de_DE.UTF-8 UTF-8' >> /etc/locale.gen && \
    locale-gen

# --------------------------------------------------
# Install yay
# --------------------------------------------------

# Build and install yay as user abc
RUN mkdir -p /tmp/go-cache /tmp/go-mod-cache /tmp/yay-git && \
    chown -R abc:abc /tmp/go-cache /tmp/go-mod-cache /tmp/yay-git && \
    git clone https://aur.archlinux.org/yay-git.git /tmp/yay-git && \
    chown -R abc:abc /tmp/yay-git && \
    su -s /bin/bash abc -c \
        'cd /tmp/yay-git && \
         export GOCACHE=/tmp/go-cache && \
         export GOMODCACHE=/tmp/go-mod-cache && \
         makepkg -si --noconfirm' && \
    rm -rf /tmp/yay-git /tmp/go-cache /tmp/go-mod-cache

# --------------------------------------------------
# PyCharm desktop entry
# --------------------------------------------------

RUN mkdir -p /etc/xdg/autostart && \
    printf '%s\n' \
        '[Desktop Entry]' \
        'Version=1.0' \
        'Type=Application' \
        'Name=PyCharm Community Edition' \
        'Comment=Python IDE for Professional Developers' \
        'Exec=/usr/bin/pycharm %f' \
        'Icon=pycharm' \
        'Terminal=false' \
        'StartupNotify=true' \
        'StartupWMClass=jetbrains-pycharm-ce' \
        'Categories=Development;IDE;' \
        > /etc/xdg/autostart/pycharm.desktop

# --------------------------------------------------
# Install PyCharm plugins
# --------------------------------------------------

# Prepare PyCharm configuration directories
RUN mkdir -p \
    /home/abc/.config \
    /home/abc/.cache \
    /home/abc/.local/share \
    /tmp/xdg-runtime-abc && \
    chown -R abc:abc \
    /home/abc/.config \
    /home/abc/.cache \
    /home/abc/.local \
    /tmp/xdg-runtime-abc && \
    chmod 700 /tmp/xdg-runtime-abc

# Install PyCharm plugins
RUN su -s /bin/bash abc -c '\
    export HOME=/home/abc && \
    export XDG_CONFIG_HOME=/home/abc/.config && \
    export XDG_CACHE_HOME=/home/abc/.cache && \
    export XDG_DATA_HOME=/home/abc/.local/share && \
    export XDG_RUNTIME_DIR=/tmp/xdg-runtime-abc && \
    pycharm installPlugins me.lensvol.blackconnect && \
    pycharm installPlugins org.sonarlint.idea && \
    pycharm installPlugins com.codeium.intellij && \
    pycharm installPlugins com.leinardi.pycharm.mypy \
'

# --------------------------------------------------
# BlackConnect configuration
# --------------------------------------------------

RUN mkdir -p /home/abc/.config/JetBrains/PyCharm2026.3/options && \
    printf '%s\n' \
        '<application>' \
        '  <component name="BlackConnectGlobalSettings" bindOnHostname="127.0.0.1" blackdBinaryPath="/usr/sbin/blackd"/>' \
        '</application>' \
        > /home/abc/.config/JetBrains/PyCharm2026.3/options/other.xml && \
    chown -R abc:abc /home/abc/.config


# --------------------------------------------------
# Python packages
# --------------------------------------------------

RUN mkdir -p \
    /home/abc/.local \
    /home/abc/.cache/pip && \
    chown -R abc:abc /home/abc/.local /home/abc/.cache

RUN su -s /bin/bash abc -c '\
    export HOME=/home/abc && \
    export XDG_CACHE_HOME=/home/abc/.cache && \
    export PYTHONUSERBASE=/home/abc/.local && \
    python -m pip install \
        --user \
        --break-system-packages \
        --no-cache-dir \
        --upgrade \
        "sqlalchemy[asyncio]" \
        asyncmy \
        "python-telegram-bot[all]" \
'



# --------------------------------------------------
# Additional AUR packages
# --------------------------------------------------

RUN su -s /bin/bash abc -c '\
    export HOME=/home/abc && \
    export XDG_CACHE_HOME=/home/abc/.cache && \
    yay -S --noconfirm \
        python-types-pyyaml \
        sqlacodegen \
'


