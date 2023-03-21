# The Tournesol configuration of Plausible Analytics

### Description

This repository modifies the default `docker-compose.yml` file of the forked repository to adapt it to the Tournesol infrastructure.

### Branches and life cycles

#### `master`

A perfect copy of the upstream `master` branch.

It can be synced regularly with the upstream, no other modification is expected.

#### `tournesol-deployment`

The branch that must be tagged and used to deploy Plausible Analytics on our infrastructure.

It contains a customized `docker-compose.yml` file, and could host other relevant modifications.

When `master` is updated, it can be merged into this branch.

New feature branches should be created from `tournesol-deployment`, be reviewed, and should be merged into `tournesol-deployment`.

### Releases

The `tournesol-deployment` should be tagged. Those tags will be used by our deployment recipe.

#### How to create a new release?

Use the command `git tag -a` to create new tag and annotate it with a concise message. The tag must follow the pattern `yyyy.mm.dd`.

Example with a tag created the 2nd of March 2023

```
git tag -a 2023.03.02
```