## 0.0.8

### Toolchain

- Updated the pinned Flutter stable SDK from `3.50.3` to `3.50.4`.
- The minimum supported Flutter SDK remains unchanged.

### Data

- Updated the country, subdivision, and city snapshot.
- Updated the upstream database commit from `d6b34cb26fdc6b2912a3babab6e20e0af782bd20` to `b15b75a577b09898eca7a50821f9a3ea578f1fc0`.

### Validation

- Passed formatting, analysis, tests, snapshot integrity, Nigeria regression, and pub.dev publication dry-run.

## 0.0.7

### Toolchain

- Updated the pinned Flutter stable SDK from `3.47.9` to `3.50.3`.
- The minimum supported Flutter SDK remains unchanged.

### Data

- Updated the country, subdivision, and city snapshot.
- Updated the upstream database commit from `925204e26d6a478f6b8af56eb516030b00e38e0a` to `d6b34cb26fdc6b2912a3babab6e20e0af782bd20`.

### Validation

- Passed formatting, analysis, tests, snapshot integrity, Nigeria regression, and pub.dev publication dry-run.

## 0.0.6

### Toolchain

- Updated the pinned Flutter stable SDK from `3.47.5` to `3.47.9`.
- The minimum supported Flutter SDK remains unchanged.

### Data

- Updated the country, subdivision, and city snapshot.
- Updated the upstream database commit from `54ab470dae7d13d3af505c9e0217d5d1e3f1cce0` to `925204e26d6a478f6b8af56eb516030b00e38e0a`.

### Validation

- Passed formatting, analysis, tests, snapshot integrity, Nigeria regression, and pub.dev publication dry-run.

## 0.0.5

### Toolchain

- Updated the pinned Flutter stable SDK from `3.47.2` to `3.47.5`.
- The minimum supported Flutter SDK remains unchanged.

### Data

- Updated the country, subdivision, and city snapshot.
- Updated the upstream database commit from `81d127720a3da919c5d3da95a662316626a1ce49` to `54ab470dae7d13d3af505c9e0217d5d1e3f1cce0`.

### Validation

- Passed formatting, analysis, tests, snapshot integrity, Nigeria regression, and pub.dev publication dry-run.

## 0.0.4

### Toolchain

- Updated the pinned Flutter stable SDK from `3.44.8` to `3.47.2`.
- The minimum supported Flutter SDK remains unchanged.

### Validation

- Passed formatting, analysis, tests, snapshot integrity, Nigeria regression, and pub.dev publication dry-run.

## 0.0.3

### Automation

- Repaired release validation for the current GitHub-hosted Ubuntu runner.
- Made automated failure reporting create its required labels.

### Validation

- Passed formatting, analysis, tests, snapshot integrity, Nigeria regression, and pub.dev publication dry-run.

## 0.0.2

### Data

- Updated the country, subdivision, and city snapshot.
- Preserved verified upstream commit `81d127720a3da919c5d3da95a662316626a1ce49` while normalizing deterministic snapshot encoding.

### Reliability and release automation

- Made gzip snapshot generation byte-identical across macOS and Linux.
- Added an active pull-request-only release design with strict required checks,
  branch refresh, and squash auto-merge.
- Added post-merge release-tag verification and tag-only pub.dev OIDC
  publication.
- Corrected CI formatting and pull-request version-policy validation.

### Validation

- Passed formatting, analysis, tests, snapshot integrity, Nigeria regression, and pub.dev publication dry-run.

## 0.0.1

- Initial development release.
- Added country, subdivision, and city models.
- Added lazy per-country snapshot loading.
- Added search and lookup APIs.
- Added a customizable country-aware phone form field.
- Added a customizable searchable country-picker dialog.
- Added deterministic upstream snapshot generation.
- Added snapshot integrity validation.
- Added fully automated monthly Flutter-major and upstream-data releases.
- Added Nigeria regression coverage for Rivers State and Port Harcourt.
