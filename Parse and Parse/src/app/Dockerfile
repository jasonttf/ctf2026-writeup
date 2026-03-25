FROM php:8.5-cli

RUN apt update && \
    apt install -y nginx

COPY ./config/default.conf /etc/nginx/conf.d
COPY ./config/php.ini /usr/local/etc/php/php.ini

COPY ./src /var/www/html

RUN chown -R www-data:www-data /var/www/html && \
    rm /var/www/html/index.nginx-debian.html

RUN mkdir -p /var/run && chown www-data:www-data /var/run

COPY ./docker-entrypoint.sh /docker-entrypoint.sh
RUN chmod +x /docker-entrypoint.sh

WORKDIR /var/www/html
ENTRYPOINT [ "/docker-entrypoint.sh" ]