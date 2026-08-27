FROM glash/tiwi-lock-app:8efdeec2-2151-4d03-bb72-cdbfd3eabb87
WORKDIR /app
COPY .env .env.production .env.local .env.production.local ./
ENV NEXT_TELEMETRY_DISABLED=1
RUN npm run build
