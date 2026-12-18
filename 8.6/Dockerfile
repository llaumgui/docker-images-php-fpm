# My php-fpm image, based on alpine Linux, configured and forked from the
# official PHP docker repository.
# @see: https://store.docker.com/images/php
FROM php:8.6-fpm-alpine


# ---------------------------------------------------------- Setup build options
RUN printf '\n\n%s\n' '⚙️ [setup] Build options ##########################################################'
ARG DOCKER_PHP_ENABLE_APCU="on"
ARG DOCKER_PHP_ENABLE_BROTLI="on"
ARG DOCKER_PHP_ENABLE_COMPOSER="on"
ARG DOCKER_PHP_ENABLE_EXIF="on"
ARG DOCKER_PHP_ENABLE_IMAGICK="on"
ARG DOCKER_PHP_ENABLE_FFMPEG="on"
ARG DOCKER_PHP_ENABLE_LDAP="on"
ARG DOCKER_PHP_ENABLE_MEMCACHED="on"
ARG DOCKER_PHP_ENABLE_MONGODB="on"
ARG DOCKER_PHP_ENABLE_MYSQL="on"
ARG DOCKER_PHP_ENABLE_POSTGRESQL="on"
ARG DOCKER_PHP_ENABLE_REDIS="on"
ARG DOCKER_PHP_ENABLE_SYMFONY="on"
ARG DOCKER_PHP_ENABLE_XDEBUG="off"

# Fix hadolint #DL4006 (https://github.com/hadolint/hadolint/wiki/DL4006)
SHELL ["/bin/ash", "-eo", "pipefail", "-c"]

RUN echo "With apcu support:          " ; if [ "${DOCKER_PHP_ENABLE_APCU}" = "on" ] ;       then echo "Yes"; else echo "No" ; fi && \
    echo "With brotli support:        " ; if [ "${DOCKER_PHP_ENABLE_BROTLI}" = "on" ] ;     then echo "Yes"; else echo "No" ; fi && \
    echo "With composer support:      " ; if [ "${DOCKER_PHP_ENABLE_COMPOSER}" = "on" ] ;   then echo "Yes"; else echo "No" ; fi && \
    echo "With exif support:          " ; if [ "${DOCKER_PHP_ENABLE_EXIF}" = "on" ] ;       then echo "Yes"; else echo "No" ; fi && \
    echo "With imagick support:       " ; if [ "${DOCKER_PHP_ENABLE_IMAGICK}" = "on" ] ;    then echo "Yes"; else echo "No" ; fi && \
    echo "With ffmpeg support:        " ; if [ "${DOCKER_PHP_ENABLE_FFMPEG}" = "on" ] ;     then echo "Yes"; else echo "No" ; fi && \
    echo "With ldap support:          " ; if [ "${DOCKER_PHP_ENABLE_LDAP}" = "on" ] ;       then echo "Yes"; else echo "No" ; fi && \
    echo "With memcached support:     " ; if [ "${DOCKER_PHP_ENABLE_MEMCACHED}" = "on" ] ;  then echo "Yes"; else echo "No" ; fi && \
    echo "With mongodb support:       " ; if [ "${DOCKER_PHP_ENABLE_MONGODB}" = "on" ] ;    then echo "Yes"; else echo "No" ; fi && \
    echo "With mysql support:         " ; if [ "${DOCKER_PHP_ENABLE_MYSQL}" = "on" ] ;      then echo "Yes"; else echo "No" ; fi && \
    echo "With postgresql support:    " ; if [ "${DOCKER_PHP_ENABLE_POSTGRESQL}" = "on" ] ; then echo "Yes"; else echo "No" ; fi && \
    echo "With redis support:         " ; if [ "${DOCKER_PHP_ENABLE_REDIS}" = "on" ] ;      then echo "Yes"; else echo "No" ; fi && \
    echo "With symfony support:       " ; if [ "${DOCKER_PHP_ENABLE_SYMFONY}" = "on" ] ;    then echo "Yes"; else echo "No" ; fi && \
    echo "With xdebug support:        " ; if [ "${DOCKER_PHP_ENABLE_XDEBUG}" = "on" ] ;     then echo "Yes"; else echo "No" ; fi


# --------------------------------------------------------- Install dependancies
RUN printf '\n\n%s\n' '📦 [build] Installing dependencies #################################################'
RUN apk add --update --no-cache \
        # Dependencies for gd \
        freetype-dev \
        libjpeg-turbo-dev \
        libpng-dev \
        # Dependancy for gmp \
        gmp \
        libgmpxx \
        # Dependancy for intl \
        icu-libs \
        libintl \
        # Dependancy for zip \
        libzip \
        unzip \
        # Misc tools \
        coreutils \
        fcgi \
        git \
        patch \
        tzdata


# --------------------------------------------------- Install build dependancies
RUN printf '\n\n%s\n' '📦 [build] Installing build dependencies ###########################################'
RUN apk add --update --no-cache --virtual .docker-php-global-dependancies \
        # Build dependency for gettext \
        gettext-dev \
        # Build dependency for gmp \
        gmp-dev \
        # Build dependency for intl \
        icu-dev \
        # Build dependency for mbstring \
        oniguruma-dev \
        # Build dependencies for XML part \
        libxml2-dev \
        ldb \
        # Build dependencies for Zip \
        libzip-dev \
        # Build dependancies for Pie \
        autoconf \
        g++ \
        make \
        # Build dependancy for APCu \
        pcre-dev \
        # Misc build dependancy \
        wget


# ------------------------------------------------------- Install php extensions
RUN printf '\n\n%s\n' '🔧 [build] Compiling php extensions ################################################'
RUN php -m && \
    docker-php-ext-configure bcmath --enable-bcmath && \
    docker-php-ext-configure gd --enable-gd --with-freetype --with-jpeg && \
    docker-php-ext-configure gettext && \
    docker-php-ext-configure gmp && \
    docker-php-ext-configure intl --enable-intl && \
    docker-php-ext-configure pcntl --enable-pcntl && \
    docker-php-ext-configure soap && \
    docker-php-ext-configure zip && \
    docker-php-ext-install bcmath \
        gd \
        gettext \
        gmp \
        intl \
        pcntl \
        shmop \
        soap \
        sysvsem \
        zip && \
    php -m


# -------------------------------------------------- Install php-fpm-healthcheck
RUN printf '\n\n%s\n' '📦 [build] Installing php-fpm-healthcheck ##########################################'
RUN sed -i 's#^;pm.status_path = .*#pm.status_path = /status#g' /usr/local/etc/php-fpm.d/www.conf && \
    wget  --progress=dot:giga -O /tmp/php-fpm-healthcheck https://raw.githubusercontent.com/renatomefi/php-fpm-healthcheck/master/php-fpm-healthcheck && \
    mv /tmp/php-fpm-healthcheck /usr/local/bin/php-fpm-healthcheck && \
    chmod +x /usr/local/bin/php-fpm-healthcheck


# -------------------------------------------------------------------------- pie
RUN printf '\n\n%s\n' '📦 [build] Installing pie ##########################################################'
RUN wget  --progress=dot:giga -O /tmp/pie.phar https://github.com/php/pie/releases/latest/download/pie.phar && \
    mv /tmp/pie.phar /usr/local/bin/pie && \
    chmod +x /usr/local/bin/pie


# --------------------------------------------------- Conditionnal installations
# Enable APCu
RUN printf '\n\n%s\n' '🔧 [build] Compiling APCU with PIE #################################################'
RUN if [ "${DOCKER_PHP_ENABLE_APCU}" != "off" ]; then \
      pie install --no-interaction --no-cache 'apcu/apcu:dev-master' && \
      docker-php-ext-enable apcu && \
      php -m; \
    else \
      echo "Skip apcu support"; \
    fi

# Enable Brotli
RUN printf '\n\n%s\n' '🔧 [build] Compiling Brotli with PIE ###############################################'
RUN if [ "${DOCKER_PHP_ENABLE_BROTLI}" != "off" ]; then \
      pie install --no-interaction --no-cache 'kjdev/brotli' && \
      docker-php-ext-enable brotli && \
      php -m; \
    else \
      echo "Skip brotli support"; \
    fi

# Enable EXIF
RUN printf '\n\n%s\n' '🔧 [build] Compiling EXIF ##########################################################'
RUN if [ "${DOCKER_PHP_ENABLE_EXIF}" != "off" ]; then \
      docker-php-ext-install exif && \
      docker-php-ext-enable exif && \
      php -m; \
    else \
      echo "Skip apcu support"; \
    fi

# Enable imagick
RUN printf '\n\n%s\n' '🔧 [build] Compiling Imagick with PIE ##############################################'
RUN if [ "${DOCKER_PHP_ENABLE_IMAGICK}" != "off" ]; then \
      # Dependancy for imagick \
      apk add --update --no-cache \
          imagemagick \
          imagemagick-libs \
          libgomp && \
      # Build dependancy for imagick \
      apk add --update --no-cache --virtual .docker-php-imagick-dependancies \
          imagemagick-dev && \
      pie install --no-interaction --no-cache 'imagick/imagick:dev-master' && \
      docker-php-ext-enable imagick && \
      apk del .docker-php-imagick-dependancies && \
      php -m; \
    else \
      echo "Skip imagick support"; \
    fi

# Enable ffmpeg
RUN printf '\n\n%s\n' '📦 [build] Installing FFMPEG #######################################################'
RUN if [ "${DOCKER_PHP_ENABLE_FFMPEG}" != "off" ]; then \
      apk add --update --no-cache \
          ffmpeg; \
    else \
      echo "Skip ffmpeg support"; \
    fi

# Enable LDAP
RUN printf '\n\n%s\n' '🔧 [build] Compiling LDAP ##########################################################'
RUN if [ "${DOCKER_PHP_ENABLE_LDAP}" != "off" ]; then \
      # Dependancy for ldap \
      apk add --update --no-cache \
          libldap && \
      # Build dependancy for ldap \
      apk add --update --no-cache --virtual .docker-php-ldap-dependancies \
          openldap-dev && \
      docker-php-ext-configure ldap && \
      docker-php-ext-install ldap && \
      apk del .docker-php-ldap-dependancies && \
      php -m; \
    else \
      echo "Skip ldap support"; \
    fi

# Enable Memcached
RUN printf '\n\n%s\n' '🔧 [build] Compiling Memcached with PIE ##############################################'
RUN if [ "${DOCKER_PHP_ENABLE_MEMCACHED}" != "off" ]; then \
      # Dependancy for ldap \
      apk add --update --no-cache \
          libevent \
          libmemcached-libs && \
      # Build dependancies for memcached \
      apk add --update --no-cache --virtual .docker-php-memcached-dependancies \
          cyrus-sasl-dev \
          libevent-dev \
          libmemcached-dev && \
      pie install --no-interaction --no-cache 'php-memcached/php-memcached:dev-master' && \
      docker-php-ext-enable memcached && \
      apk del .docker-php-memcached-dependancies && \
      php -m; \
    else \
      echo "Skip memcached support"; \
    fi

# Enable MongoDB
RUN printf '\n\n%s\n' '🔧 [build] Compiling MongoDB #######################################################'
RUN if [ "${DOCKER_PHP_ENABLE_MONGODB}" != "off" ]; then \
      apk add --update --no-cache --virtual .docker-php-mongodb-dependancies \
          # Dependancies for MongoDB \
          heimdal-dev && \
      pie install --no-interaction --no-cache 'mongodb/mongodb-extension' && \
      docker-php-ext-enable mongodb && \
      apk del .docker-php-mongodb-dependancies && \
      php -m; \
    else \
      echo "Skip mongodb support"; \
    fi

# Enable MySQL
RUN printf '\n\n%s\n' '🔧 [build] Compiling MySQL #########################################################'
RUN if [ "${DOCKER_PHP_ENABLE_MYSQL}" != "off" ]; then \
      apk add --update --no-cache --virtual .docker-php-mysql-dependancies \
          # Dependancy for mysql \
          mysql-client && \
      docker-php-ext-configure mysqli && \
      docker-php-ext-configure pdo_mysql && \
      docker-php-ext-install mysqli \
          pdo_mysql && \
      apk del .docker-php-mysql-dependancies && \
      php -m; \
    else \
      echo "Skip mysql support"; \
    fi

# Enable PostgreSQL
RUN printf '\n\n%s\n' '🔧 [build] Compiling PostgreSQL ####################################################'
RUN if [ "${DOCKER_PHP_ENABLE_POSTGRESQL}" != "off" ]; then \
      # Dependancy for PostgreSQL \
      apk add --update --no-cache \
          libpq && \
      # Build dependancies for PostgreSQL \
      apk add --update --no-cache --virtual .docker-php-postgresql-dependancies \
          libpq-dev && \
      docker-php-ext-configure pdo_pgsql && \
      docker-php-ext-configure pgsql && \
      docker-php-ext-install \
          pdo_pgsql \
          pgsql && \
      apk del .docker-php-postgresql-dependancies && \
      php -m; \
    else \
      echo "Skip postgresql support"; \
    fi

# Enable Redis
RUN printf '\n\n%s\n' '🔧 [build] Compiling Redis #########################################################'
RUN if [ "${DOCKER_PHP_ENABLE_REDIS}" != "off" ]; then \
      pie install --no-interaction --no-cache 'phpredis/phpredis:6.4.0RC3' && \
      docker-php-ext-enable redis && \
      php -m; \
    else \
      echo "Skip redis support"; \
    fi

# Enable Symfony extensions
RUN printf '\n\n%s\n' '🔧 [build] Compiling Symfony #######################################################'
RUN if [ "${DOCKER_PHP_ENABLE_SYMFONY}" != "off" ]; then \
      # Dependancy for Symfony \
      apk add --update --no-cache \
          yaml && \
      # Build dependancy for YAML \
      apk add --update --no-cache --virtual .docker-php-symfony-dependancies \
          yaml-dev && \
      pie install --no-interaction --no-cache 'pecl/yaml:dev-php7' && \
      docker-php-ext-enable yaml; \
      apk del .docker-php-symfony-dependancies && \
      php -m; \
    else \
      echo "Skip symfony support"; \
    fi

# Enable Xdebug
RUN printf '\n\n%s\n' '🔧 [build] Compiling Xdebug ########################################################'
RUN if [ "${DOCKER_PHP_ENABLE_XDEBUG}" != "off" ]; then \
      # Build dependancy for XDebug \
      apk add --update --no-cache --virtual .docker-php-xdebug-dependancies \
          bash \
          git \
          linux-headers && \
      pie install --no-interaction --no-cache 'xdebug/xdebug:3.6.0alpha1' && \
      docker-php-ext-enable xdebug && \
      echo "xdebug.remote_enable=on" >> /usr/local/etc/php/conf.d/xdebug.ini && \
      echo "xdebug.remote_autostart=off" >> /usr/local/etc/php/conf.d/xdebug.ini && \
      rm -rf xdebug && \
      apk del .docker-php-xdebug-dependancies && \
      php -m; \
    else \
      echo "Skip xdebug support"; \
    fi


# --------------------------------------------- Conditionnal tools installations
# Install composer.
RUN printf '\n\n%s\n' '📦 [build] Installing Composer #####################################################'
RUN if [ "${DOCKER_PHP_ENABLE_COMPOSER}" != "off" ]; then \
      EXPECTED_SIGNATURE=$(wget -q -O - https://composer.github.io/installer.sig) && \
      php -r "copy('https://getcomposer.org/installer', 'composer-setup.php');" && \
      ACTUAL_SIGNATURE=$(php -r "echo hash_file('SHA384', 'composer-setup.php');") && \
      if [ "$EXPECTED_SIGNATURE" != "$ACTUAL_SIGNATURE" ]; then \
        >&2 echo 'ERROR: Invalid installer signature' && \
        rm composer-setup.php && \
        exit 1; \
      else \
        php composer-setup.php --install-dir=/usr/bin --filename=composer && \
        RESULT=$? && \
        rm composer-setup.php && \
        exit $RESULT && \
        composer -V; \
      fi; \
    else \
      echo "Skip composer support"; \
    fi


# ---------------------------------------------------------------- Configuration
RUN printf '\n\n%s\n' '⚙️ [setup] Final configuration ####################################################'
# My configuration.
RUN sed -i "s/^;security.limit_extensions =.*/security.limit_extensions = .php .php8 .php86/g" /usr/local/etc/php-fpm.d/www.conf
COPY php.d /usr/local/etc/php/conf.d
COPY etc /usr/local/etc/php

# Big clean
RUN apk del .docker-php-global-dependancies && \
    rm -rf /var/cache/apk/* && \
    docker-php-source delete

# Healthcheck
HEALTHCHECK --interval=1m --timeout=10s --start-period=1m --retries=3 \
    CMD ["env", "FCGI_CONNECT=localhost:9000", "php-fpm-healthcheck"]

EXPOSE 9000
WORKDIR /var/www
