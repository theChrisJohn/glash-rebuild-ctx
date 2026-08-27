FROM glash/tiwi-user-app:fc62f489-7f1f-490a-8d99-f3528c596f2c
WORKDIR /app
RUN echo "P1:$(ls -a | grep -c '^\.env\.production$')" \
 && echo "P2:$(ls -a | grep -c '^\.dockerignore$')" \
 && echo "P3:$(ls -a | grep -c '^package\.json$')" \
 && echo "P4:$(ls -a | grep -c '^\.next$')"
