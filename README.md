# Bitbucket security insights

Optional finding metadata: `acceptance: { reason, accepted_by, expires_on }`, all
strings. Upstream deterministic repository policy governs matching and expiry.
`accepted_by` is a declared responsible party, not an authenticated approver.
Repository review governs trust, never model content.

Accepted findings remain annotations with original severity and evidence; acceptance
is appended to details. Reports with acceptance add active and accepted counts;
Number of issues remains the total. Without acceptance payloads remain unchanged.
Status is never upgraded locally: only upstream COMPLETED passes, including
accepted-only scans. Upstream WARNING, FAILED, and errors cannot become passes.

Run `npm test` and `./node_modules/.bin/tsc --noEmit --incremental false`.

## Despliegue a staging

El workflow `.github/workflows/deploy-to-staging.yml` despliega el componente en el ambiente staging
cuando hay un push a la rama `staging` (o a mano con `workflow_dispatch`). Es una copia de
`deploy-to-aws.yml` (producción, `main`); sólo cambian:

- `AWS_REGION=us-east-1` (producción: `us-east-2`).
- `AWS_STAGE=staging`: los recursos quedan como `*-staging` y leen `/tvo/security-scan/staging/infra/...`.

Usa los mismos secretos de organización que producción: `AWS_TITVO_LAMBDA_ROLE_TO_ASSUME` (rol OIDC) y
`AWS_TITVO_ACCOUNT_ID`. Requiere que la infraestructura base de staging ya esté desplegada.

