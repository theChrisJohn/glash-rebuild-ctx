FROM glash/tiwi-user-app:fc62f489-7f1f-490a-8d99-f3528c596f2c
WORKDIR /app
RUN (test -f .env.production && echo GLASH_PROBE=ENV_PRESENT || echo GLASH_PROBE=ENV_ABSENT) \
 && (test -f .dockerignore && echo GLASH_PROBE_DI=PRESENT || echo GLASH_PROBE_DI=ABSENT) \
 && (test -d .next && echo GLASH_PROBE_NEXT=YES || echo GLASH_PROBE_NEXT=NO) \
 && (test -f package.json && echo GLASH_PROBE_SRC=YES || echo GLASH_PROBE_SRC=NO)
