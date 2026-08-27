# Re-run the Next build for tiwi-user-app with its env files present.
# The original build ran on a pre-v21 agent, so the repo's own .dockerignore
# stripped the generated .env files and every NEXT_PUBLIC_* was inlined as
# undefined. The glash Next image keeps the full source (COPY --from=builder
# /app /app), so the build can simply be repeated on top of it.
FROM glash/tiwi-user-app:fc62f489-7f1f-490a-8d99-f3528c596f2c
WORKDIR /app
COPY .env .env.production .env.local .env.production.local ./
ENV NEXT_TELEMETRY_DISABLED=1
ENV NODE_ENV=production
RUN npm run build
ENV PORT=3223
EXPOSE 3223
CMD ["sh", "-c", "npm run start -- -p 3223"]
