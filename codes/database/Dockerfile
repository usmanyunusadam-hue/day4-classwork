FROM postgres:15-alp[ine
COPY init-database.sql /docker-entrypoint-initdb.d/
ENV POSTGRES_DB=nimc_db
ENV POSTGRES_DB-USER=nimc_user
ENV POSTGRES_PASSWORD=nimc_password
EXPOSE 5432