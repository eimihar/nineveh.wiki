A non CI/CD controlled workflow

# development
## branching strategies
#### feature branching
- master remains as release/stable branch
- deleted on feature completion

#### long-lived dev branch
- master remains as release/stable branch
- `git merge dev` on master on merge back

#### master branch only
- suitable for team size under 3 or less.

# release
## pushes
### weekly
#### release time allocation
- branch merge process
- staging test (optional)
- release

### hotfix
#### strategy
##### direct to master commit
- faster, not having to deal with merge and conflict
##### branched out hotfix development
- branch out for development
- branch in on hotfix release

## versioning
- use [semver](https://semver.org/)