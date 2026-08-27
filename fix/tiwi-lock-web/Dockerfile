FROM glash/tiwi-lock-web:c9f40888-e581-4544-ae68-ea2972c43fbb
WORKDIR /app
COPY .env .env.production .env.local .env.production.local ./
ENV NEXT_TELEMETRY_DISABLED=1
RUN npm run build
