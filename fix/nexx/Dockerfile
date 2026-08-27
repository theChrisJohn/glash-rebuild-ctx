# Re-run the Next build for nexx with its env files present.
# The original build ran on a pre-v21 agent, so the repo's own .dockerignore
# stripped the generated .env files and every NEXT_PUBLIC_* was inlined as
# undefined. The glash Next image keeps the full source (COPY --from=builder
# /app /app), so the build can simply be repeated on top of it.
FROM glash/nexx:bf0b1d1e-3739-4b4f-9dfc-3ac28ce2148b
WORKDIR /app
COPY .env .env.production .env.local .env.production.local ./
ENV NEXT_TELEMETRY_DISABLED=1
ENV NODE_ENV=production
RUN npm run build
ENV PORT=3185
EXPOSE 3185
CMD ["sh", "-c", "npm run start -- -p 3185"]
