FROM glash/tiwi-lock-app:8efdeec2-2151-4d03-bb72-cdbfd3eabb87
WORKDIR /app
RUN (test -f .env.production && echo GLASH_PROBE=ENV_PRESENT || echo GLASH_PROBE=ENV_ABSENT) \
 && (test -f .dockerignore && echo GLASH_PROBE_DI=PRESENT || echo GLASH_PROBE_DI=ABSENT) \
 && (test -d .next && echo GLASH_PROBE_NEXT=YES || echo GLASH_PROBE_NEXT=NO) \
 && (test -f package.json && echo GLASH_PROBE_SRC=YES || echo GLASH_PROBE_SRC=NO)
