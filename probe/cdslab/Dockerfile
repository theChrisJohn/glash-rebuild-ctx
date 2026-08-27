FROM glash/cdslab:f4a1de8b-b4e7-4b0f-868d-65f84254f420
WORKDIR /app
RUN (test -f .env.production && echo GLASH_PROBE=ENV_PRESENT || echo GLASH_PROBE=ENV_ABSENT) \
 && (test -f .dockerignore && echo GLASH_PROBE_DI=PRESENT || echo GLASH_PROBE_DI=ABSENT) \
 && (test -d .next && echo GLASH_PROBE_NEXT=YES || echo GLASH_PROBE_NEXT=NO) \
 && (test -f package.json && echo GLASH_PROBE_SRC=YES || echo GLASH_PROBE_SRC=NO)
