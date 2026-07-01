# simple-web-server

To uninstall dependencies:
brew uninstall --ignore-dependencies ca-certificates libunistring gettext icu4c@78 openssl@3 krb5 lz4 readline xz zstd postgresql@15

CREATE ROLE luciomoraes WITH LOGIN SUPERUSER PASSWORD 'luciomoraes';
CREATE DATABASE luciomoraes OWNER luciomoraes;