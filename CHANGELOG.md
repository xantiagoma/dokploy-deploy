# Changelog


## v0.0.15

[compare changes](https://github.com/xantiagoma/dokploy-deploy/compare/v0.0.14...v0.0.15)

### 🩹 Fixes

- **pulumi:** Adopt an existing domain only on the same host and path ([#1](https://github.com/xantiagoma/dokploy-deploy/pull/1))

### 🤖 CI

- **release:** Publish via npm trusted publishing (OIDC), fail loudly ([df7f17b](https://github.com/xantiagoma/dokploy-deploy/commit/df7f17b))

### ❤️ Contributors

- Santiago Montoya A. ([@xantiagoma](https://github.com/xantiagoma))
- Santiago Montoya ([@xantiagoma](https://github.com/xantiagoma))

## v0.0.14

[compare changes](https://github.com/xantiagoma/dokploy-deploy/compare/v0.0.13...v0.0.14)

### 🩹 Fixes

- **release:** Resolve catalog: specs before npm publish ([cf2a45e](https://github.com/xantiagoma/dokploy-deploy/commit/cf2a45e))

### ❤️ Contributors

- Santiago Montoya ([@xantiagoma](https://github.com/xantiagoma))

## v0.0.13

[compare changes](https://github.com/xantiagoma/dokploy-deploy/compare/v0.0.12...v0.0.13)

### 🩹 Fixes

- **pulumi:** Prevent replace storm on provider version bump ([60fb8e0](https://github.com/xantiagoma/dokploy-deploy/commit/60fb8e0))

### 📖 Documentation

- Document diffProps replace-storm guard ([887eaf5](https://github.com/xantiagoma/dokploy-deploy/commit/887eaf5))

### ❤️ Contributors

- Santiago Montoya ([@xantiagoma](https://github.com/xantiagoma))

## v0.0.12

[compare changes](https://github.com/xantiagoma/dokploy-deploy/compare/v0.0.11...v0.0.12)

### 🩹 Fixes

- **api-client:** Guard empty response body in transport ([848fd8c](https://github.com/xantiagoma/dokploy-deploy/commit/848fd8c))

### 📖 Documentation

- Document Cloudflare domain config (https + certificateType) ([8a70b05](https://github.com/xantiagoma/dokploy-deploy/commit/8a70b05))
- Document two-stage release flow (local tag → CI publish) ([11d972e](https://github.com/xantiagoma/dokploy-deploy/commit/11d972e))

### 🏡 Chore

- **api-client:** Regenerate from upstream OpenAPI spec ([c4eab25](https://github.com/xantiagoma/dokploy-deploy/commit/c4eab25))

### ❤️ Contributors

- Santiago Montoya ([@xantiagoma](https://github.com/xantiagoma))

## v0.0.11

[compare changes](https://github.com/xantiagoma/dokploy-deploy/compare/v0.0.10...v0.0.11)

### 🩹 Fixes

- **pulumi:** Catch deploy errors in serialized closure context ([634c721](https://github.com/xantiagoma/dokploy-deploy/commit/634c721))

### ❤️ Contributors

- Santiago Montoya ([@xantiagoma](https://github.com/xantiagoma))

## v0.0.10

[compare changes](https://github.com/xantiagoma/dokploy-deploy/compare/v0.0.9...v0.0.10)

### 🚀 Enhancements

- **pulumi:** Deploy on create (adopt) for all resource types ([a644195](https://github.com/xantiagoma/dokploy-deploy/commit/a644195))

### ❤️ Contributors

- Santiago Montoya ([@xantiagoma](https://github.com/xantiagoma))

## v0.0.9

[compare changes](https://github.com/xantiagoma/dokploy-deploy/compare/v0.0.8...v0.0.9)

### 🚀 Enhancements

- **pulumi:** Deploy all resources after update (app, db, redis, etc.) ([daf3fb9](https://github.com/xantiagoma/dokploy-deploy/commit/daf3fb9))

### ❤️ Contributors

- Santiago Montoya ([@xantiagoma](https://github.com/xantiagoma))

## v0.0.8

[compare changes](https://github.com/xantiagoma/dokploy-deploy/compare/v0.0.7...v0.0.8)

### 🚀 Enhancements

- **pulumi:** Deploy compose services after update ([d84fe55](https://github.com/xantiagoma/dokploy-deploy/commit/d84fe55))

### ❤️ Contributors

- Santiago Montoya ([@xantiagoma](https://github.com/xantiagoma))

## v0.0.7

[compare changes](https://github.com/xantiagoma/dokploy-deploy/compare/v0.0.6...v0.0.7)

### 🩹 Fixes

- **pulumi:** Use declare for class fields to prevent output overwrites ([deffd27](https://github.com/xantiagoma/dokploy-deploy/commit/deffd27))

### ❤️ Contributors

- Santiago Montoya ([@xantiagoma](https://github.com/xantiagoma))

## v0.0.6

[compare changes](https://github.com/xantiagoma/dokploy-deploy/compare/v0.0.5...v0.0.6)

### 🩹 Fixes

- **pulumi:** Inline environment lookups to avoid closure serialization issues ([06d3fc1](https://github.com/xantiagoma/dokploy-deploy/commit/06d3fc1))

### ❤️ Contributors

- Santiago Montoya ([@xantiagoma](https://github.com/xantiagoma))

## v0.0.5

[compare changes](https://github.com/xantiagoma/dokploy-deploy/compare/v0.0.4...v0.0.5)

### 🚀 Enhancements

- **pulumi:** Adopt existing resources on create ([f7824cc](https://github.com/xantiagoma/dokploy-deploy/commit/f7824cc))

### 🩹 Fixes

- Use annotated tags so git push --follow-tags works ([c7425fa](https://github.com/xantiagoma/dokploy-deploy/commit/c7425fa))

### ❤️ Contributors

- Santiago Montoya ([@xantiagoma](https://github.com/xantiagoma))

## v0.0.4

[compare changes](https://github.com/xantiagoma/dokploy-deploy/compare/v0.0.3...v0.0.4)

### 🩹 Fixes

- Keep workspace:* in source, resolve at publish time in CI ([d542244](https://github.com/xantiagoma/dokploy-deploy/commit/d542244))

### ❤️ Contributors

- Santiago Montoya ([@xantiagoma](https://github.com/xantiagoma))

## v0.0.3

[compare changes](https://github.com/xantiagoma/dokploy-deploy/compare/v0.0.2...v0.0.3)

### 🩹 Fixes

- Custom release script that syncs workspace versions before commit ([b27c82c](https://github.com/xantiagoma/dokploy-deploy/commit/b27c82c))

### ❤️ Contributors

- Santiago Montoya ([@xantiagoma](https://github.com/xantiagoma))

## v0.0.2

[compare changes](https://github.com/xantiagoma/dokploy-deploy/compare/v0.0.1...v0.0.2)

### 🩹 Fixes

- Replace workspace:* with actual version before npm publish ([ffb34f8](https://github.com/xantiagoma/dokploy-deploy/commit/ffb34f8))

### ❤️ Contributors

- Santiago Montoya ([@xantiagoma](https://github.com/xantiagoma))

## v0.0.1


### 🚀 Enhancements

- Initial monorepo with api-client, pulumi provider, and sst components ([0e8003b](https://github.com/xantiagoma/dokploy-deploy/commit/0e8003b))
- Complete IaC ecosystem with codegen, 30 resources, CLI, and full type coverage ([cab8e79](https://github.com/xantiagoma/dokploy-deploy/commit/cab8e79))

### 🩹 Fixes

- Add bun-types for CI type checking ([b31b80d](https://github.com/xantiagoma/dokploy-deploy/commit/b31b80d))
- Remove bun types from tsconfig — not needed for published packages ([71c45f1](https://github.com/xantiagoma/dokploy-deploy/commit/71c45f1))
- Use @types/node + @types/bun for CI type checking ([2df701d](https://github.com/xantiagoma/dokploy-deploy/commit/2df701d))

### ❤️ Contributors

- Santiago Montoya ([@xantiagoma](https://github.com/xantiagoma))

