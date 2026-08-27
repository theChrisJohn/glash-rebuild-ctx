FROM glash/fluiddiv:9d83ede4-0aa8-47c0-bb4d-91fe8ccdf3ae
WORKDIR /app/apps/web
RUN echo "P1:$(ls -a | grep -c '^\.env\.production$')" \
 && echo "P2:$(ls -a | grep -c '^\.dockerignore$')" \
 && echo "P3:$(ls -a | grep -c '^package\.json$')" \
 && echo "P4:$(ls -a | grep -c '^\.next$')"
