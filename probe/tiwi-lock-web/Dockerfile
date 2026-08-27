FROM glash/tiwi-lock-web:c9f40888-e581-4544-ae68-ea2972c43fbb
WORKDIR /app
RUN echo "P1:$(ls -a | grep -c '^\.env\.production$')" \
 && echo "P2:$(ls -a | grep -c '^\.dockerignore$')" \
 && echo "P3:$(ls -a | grep -c '^package\.json$')" \
 && echo "P4:$(ls -a | grep -c '^\.next$')"
