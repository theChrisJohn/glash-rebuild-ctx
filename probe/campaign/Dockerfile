FROM glash/campaign:f1f458ef-7165-4874-9c00-c1d1a2c9b798
WORKDIR /app
RUN echo "P1:$(ls -a | grep -c '^\.env\.production$')" \
 && echo "P2:$(ls -a | grep -c '^\.dockerignore$')" \
 && echo "P3:$(ls -a | grep -c '^package\.json$')" \
 && echo "P4:$(ls -a | grep -c '^\.next$')"
