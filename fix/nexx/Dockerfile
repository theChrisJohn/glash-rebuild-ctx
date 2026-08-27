FROM glash/nexx:bf0b1d1e-3739-4b4f-9dfc-3ac28ce2148b
WORKDIR /app
COPY .env .env.production .env.local .env.production.local ./
ENV NEXT_TELEMETRY_DISABLED=1
RUN npm run build
