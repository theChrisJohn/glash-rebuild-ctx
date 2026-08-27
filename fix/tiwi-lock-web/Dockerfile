# Re-run the Next build for tiwi-lock-web with its env files present.
# The original build ran on a pre-v21 agent, so the repo's own .dockerignore
# stripped the generated .env files and every NEXT_PUBLIC_* was inlined as
# undefined. The glash Next image keeps the full source (COPY --from=builder
# /app /app), so the build can simply be repeated on top of it.
FROM glash/tiwi-lock-web:c9f40888-e581-4544-ae68-ea2972c43fbb
WORKDIR /app
COPY .env .env.production .env.local .env.production.local ./
ENV NEXT_TELEMETRY_DISABLED=1
ENV NODE_ENV=production
RUN npm run build
ENV PORT=3220
EXPOSE 3220
CMD ["sh", "-c", "npm run start -- -p 3220"]
