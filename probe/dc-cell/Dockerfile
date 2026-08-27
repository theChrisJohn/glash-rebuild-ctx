FROM glash/dc-cell:60d9eee3-465e-45bc-b019-0d6f4e31830b
WORKDIR /app
RUN (test -f .env.production && echo GLASH_PROBE=ENV_PRESENT || echo GLASH_PROBE=ENV_ABSENT) \
 && (test -f .dockerignore && echo GLASH_PROBE_DI=PRESENT || echo GLASH_PROBE_DI=ABSENT) \
 && (test -d .next && echo GLASH_PROBE_NEXT=YES || echo GLASH_PROBE_NEXT=NO) \
 && (test -f package.json && echo GLASH_PROBE_SRC=YES || echo GLASH_PROBE_SRC=NO)
