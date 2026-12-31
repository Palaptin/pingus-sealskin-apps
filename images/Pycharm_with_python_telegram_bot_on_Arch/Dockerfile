FROM lscr.io/linuxserver/webtop:arch-xfce

LABEL maintainer="Pingus"
LABEL description="Arch XFCE Desktop with Selkies and PyCharm Community Edition"

ENV TITLE="PyCharm Community - Arch XFCE"
ENV LC_ALL=C.UTF-8

# --------------------------------------------------
# German locale & system packages
# --------------------------------------------------

RUN grep -qxF 'de_DE.UTF-8 UTF-8' /etc/locale.gen || \
        echo 'de_DE.UTF-8 UTF-8' >> /etc/locale.gen && \
    locale-gen && \
    pacman -Syu --noconfirm && \
    pacman -S --needed --noconfirm \
        pipewire-jack \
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

ENV LANG=de_DE.UTF-8
ENV LANGUAGE=de_DE:de
ENV LC_ALL=de_DE.UTF-8

# --------------------------------------------------
# Install yay (without -debug package)
# --------------------------------------------------

RUN sed -i 's/\bdebug\b/!debug/' /etc/makepkg.conf && \
    mkdir -p /tmp/go-cache /tmp/go-mod-cache /tmp/yay-git && \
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
# Install PyCharm plugins into seed directory
# --------------------------------------------------

ENV PYCHARM_SEED_DIR=/opt/pycharm-seed

RUN mkdir -p \
        "${PYCHARM_SEED_DIR}/config/JetBrains/PyCharmCE2026.3/options" \
        "${PYCHARM_SEED_DIR}/data/JetBrains/PyCharmCE2026.3" \
        /home/abc/.config \
        /home/abc/.cache \
        /home/abc/.local/share \
        /home/abc/.java/.userPrefs \
        /etc/.java/.systemPrefs \
        /tmp/xdg-runtime-abc && \
    chown -R abc:abc \
        "${PYCHARM_SEED_DIR}" \
        /home/abc/.config \
        /home/abc/.cache \
        /home/abc/.local \
        /home/abc/.java \
        /tmp/xdg-runtime-abc && \
    chmod 700 /tmp/xdg-runtime-abc

RUN su -s /bin/bash abc -c '\
    export HOME=/home/abc && \
    export XDG_CONFIG_HOME=/home/abc/.config && \
    export XDG_CACHE_HOME=/home/abc/.cache && \
    export XDG_DATA_HOME=/home/abc/.local/share && \
    export XDG_RUNTIME_DIR=/tmp/xdg-runtime-abc && \
    export JAVA_TOOL_OPTIONS="-Djava.util.prefs.userRoot=/home/abc/.java/.userPrefs" && \
    pycharm installPlugins me.lensvol.blackconnect && \
    pycharm installPlugins org.sonarlint.idea && \
    pycharm installPlugins com.codeium.intellij && \
    pycharm installPlugins works.szabope.mypy \
' && \
    cp -a /home/abc/.local/share/JetBrains/PyCharmCE2026.3/. "${PYCHARM_SEED_DIR}/data/JetBrains/PyCharmCE2026.3/" && \
    test -n "$(ls -A "${PYCHARM_SEED_DIR}/data/JetBrains/PyCharmCE2026.3")" && \
    printf '%s\n' \
        '<application>' \
        '  <component name="BlackConnectGlobalSettings" bindOnHostname="127.0.0.1" blackdBinaryPath="/usr/bin/blackd"/>' \
        '</application>' \
        > "${PYCHARM_SEED_DIR}/config/JetBrains/PyCharmCE2026.3/options/other.xml" && \
    chown -R abc:abc "${PYCHARM_SEED_DIR}"

# One-time first-run seed into persistent /config (skipped after marker exists)
RUN mkdir -p /etc/cont-init.d && \
    printf '%s\n' \
        '#!/usr/bin/with-contenv bash' \
        'set -e' \
        'MARKER="/config/.pycharm-seed-v1.done"' \
        '[ -f "$MARKER" ] && exit 0' \
        'SEED_DATA="/opt/pycharm-seed/data/JetBrains/PyCharmCE2026.3"' \
        'SEED_CFG="/opt/pycharm-seed/config/JetBrains/PyCharmCE2026.3"' \
        'BASE_HOME="${HOME:-/config}"' \
        'DST_DATA="${XDG_DATA_HOME:-$BASE_HOME/.local/share}/JetBrains/PyCharmCE2026.3"' \
        'DST_CFG="${XDG_CONFIG_HOME:-$BASE_HOME/.config}/JetBrains/PyCharmCE2026.3"' \
        'mkdir -p "$DST_DATA" "$DST_CFG/options"' \
        'if [ -d "$SEED_DATA" ]; then' \
        '  for p in "$SEED_DATA"/*; do' \
        '    [ -e "$p" ] || continue' \
        '    name="$(basename "$p")"' \
        '    [ -e "$DST_DATA/$name" ] || cp -a "$p" "$DST_DATA/$name"' \
        '  done' \
        'fi' \
        'if [ -f "$SEED_CFG/options/other.xml" ] && [ ! -f "$DST_CFG/options/other.xml" ]; then' \
        '  cp -a "$SEED_CFG/options/other.xml" "$DST_CFG/options/other.xml"' \
        'fi' \
        'chown -R abc:abc "$DST_DATA" "$DST_CFG"' \
        'touch "$MARKER" && chown abc:abc "$MARKER"' \
        > /etc/cont-init.d/99-pycharm-plugins && \
    chmod +x /etc/cont-init.d/99-pycharm-plugins

# --------------------------------------------------
# AUR packages first (aligns SQLAlchemy with sqlacodegen)
# --------------------------------------------------

RUN su -s /bin/bash abc -c '\
    export HOME=/home/abc && \
    export XDG_CACHE_HOME=/home/abc/.cache && \
    yay -S --noconfirm \
        python-types-pyyaml \
        sqlacodegen \
'

# --------------------------------------------------
# Python packages (avoid conflicting sqlalchemy override)
# --------------------------------------------------

RUN mkdir -p /home/abc/.local /home/abc/.cache/pip && \
    chown -R abc:abc /home/abc/.local /home/abc/.cache && \
    su -s /bin/bash abc -c '\
    export HOME=/home/abc && \
    export XDG_CACHE_HOME=/home/abc/.cache && \
    export PYTHONUSERBASE=/home/abc/.local && \
    python -m pip install \
        --user \
        --break-system-packages \
        --no-cache-dir \
        --upgrade \
        asyncmy \
        "python-telegram-bot[all]" \
'
