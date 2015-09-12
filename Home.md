HTTP Endpoints
--------------

## Home page

```
GET /
```

## Version

```
GET /api/v1/version
```

## Projects

Supply query parameter _team_ to narrow results to a specific Team

```
GET /api/v1/projects
```

## Project Branches

```
GET /api/v1/projects/:parent/:library/branches"
```

## Builds

```
GET /api/v1/builds/:parent/:library
```

Stop a currently executing build by deleting the backing pod

```
DELETE /api/v1/builds/:id   
```

## Execute a Build Manually

```
POST /api/v1/builds/:parent/:library?branch=b1&branch=b2
```

## Logs

By buildID.  Returns a gzipped console log for this build.

```
GET /api/v1/logs/:id
```

## Artifacts

By buildID.  Returns a tar-gzipped set of artifacts for this build.

```
GET /api/v1/artifacts/:id"
```

## Post-commit hooks

By repomanager, where currently supported values are _github_ and _buildscripts_.
buildscripts is special, and is a hook to force decap to re-clone
the buildscripts repo to pick up changes.

```
POST /hooks/:repomanager
```
