FROM ubuntu:22.04
ENV TZ=Africa/Tunis
RUN ln -snf /usr/share/zoneinfo/$TZ /etc/localtime && echo $TZ > /etc/timezone
RUN apt-get -y update --fix-missing && apt-get -y upgrade
RUN apt install software-properties-common ca-certificates lsb-release apt-transport-https -y
RUN LC_ALL=C.UTF-8 add-apt-repository ppa:ondrej/php
RUN apt-get update -y

RUN apt-get install -y php8.2-fpm  php8.2-mysql php8.2-curl php8.2-memcached \
    php8.2-dom  php8.2-intl  php8.2-xml  php8.2-mbstring php8.2-gd php8.2-zip \
    nginx supervisor gettext-base \
    curl
# PHP2Shell (CVE-2026-109618 / CVE-2026-109619, unauthenticated RCE, fixed 21/10/2026 in 8.2.35): a layer of its own, so a rebuild
# fetches the fixed PHP even when the layers above come from the cache — and the build stops if PHP is still older than 8.2.35
RUN apt-get update -y && apt-get install -y --only-upgrade 'php8.2*' \
    && php -r 'exit(version_compare(PHP_VERSION, "8.2.35", ">=") ? 0 : 1);'
# pdftotext: GERA Compta reads the bank statements' PDFs (BankStatements)
RUN apt-get update -y && apt-get install -y --no-install-recommends poppler-utils
# OCR for documents saved as pictures (an OAT contract « printed to PDF », a phone photo): Rim Office reads them on the server, nothing sent out
RUN apt-get update -y && apt-get install -y --no-install-recommends tesseract-ocr tesseract-ocr-fra
# Composer, run on the app's own PHP and extensions (no --ignore-platform-reqs, no composer service):
#   docker compose run --rm --no-deps -u <uid> luya_web composer install [--no-dev]      (gera-common's `make composer-*`)
# pinned to a minor version; git: Composer reads the versions of the ./packages/* path packages from it (without it `require` and
# `update` fail: gera-common seen as dev-main); unzip only makes extraction faster (PHP's zip extension works without it)
COPY --from=composer:2.11 /usr/bin/composer /usr/bin/composer
RUN apt-get update -y && apt-get install -y --no-install-recommends git unzip
# RUN apt-get install -y php8.2-ldap
RUN apt-get clean autoclean
RUN apt-get autoremove --yes

# Configure nginx
COPY config/nginx.conf /tmp/nginx.template
ENV NGINX_SERVERNAME="LUYAPROD"
RUN envsubst '${NGINX_SERVERNAME}' < /tmp/nginx.template > /etc/nginx/nginx.conf

COPY config/fpm-pool.conf /etc/php/8.2/fpm/pool.d/www.conf
COPY config/php.ini /etc/php/8.2/fpm/conf.d/zzz_custom.ini

COPY config/supervisord.conf /etc/supervisor/conf.d/supervisord.conf

COPY ./luya.sh /usr/local/bin/luya
COPY ./setup.sh /usr/local/bin/setup

RUN chmod +x /usr/local/bin/luya
RUN chmod +x /usr/local/bin/setup

RUN mkdir -p /app
RUN mkdir -p /app/public_html

RUN mkdir -p /app/public_html/assets
RUN mkdir -p /app/runtime

RUN chmod 777 /app/public_html/assets
RUN chmod 777 /app/runtime

WORKDIR /app

COPY config/env.php /app/configs/env.php

RUN mkdir -p /var/run/php

#USER www-data:www-data

EXPOSE 80

CMD ["/usr/bin/supervisord", "-c", "/etc/supervisor/conf.d/supervisord.conf"]
