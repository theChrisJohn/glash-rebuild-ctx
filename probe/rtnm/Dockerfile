FROM glash/rtnm:8a6bf7ea-5223-48c3-8ea6-47e47eac455f
WORKDIR /app
RUN echo "P1:$(ls -a | grep -c '^\.env\.production$')" \
 && echo "P2:$(ls -a | grep -c '^\.dockerignore$')" \
 && echo "P3:$(ls -a | grep -c '^package\.json$')" \
 && echo "P4:$(ls -a | grep -c '^\.next$')"
