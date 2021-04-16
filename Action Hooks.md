# Table of Contents

* [snake\_charmer.api](#snake_charmer.api)
  * [API](#snake_charmer.api.API)
    * [on\_pull\_request\_opened](#snake_charmer.api.API.on_pull_request_opened)
    * [on\_pull\_request\_labeled](#snake_charmer.api.API.on_pull_request_labeled)
    * [on\_pull\_request\_unlabeled](#snake_charmer.api.API.on_pull_request_unlabeled)
    * [on\_pull\_request\_merged](#snake_charmer.api.API.on_pull_request_merged)

<a name="snake_charmer.api"></a>
# snake\_charmer.api

<a name="snake_charmer.api.API"></a>
## API

```python
class API()
```

Object to manage the different operations
of this program

<a name="snake_charmer.api.API.on_pull_request_opened"></a>
### on\_pull\_request\_opened

```python
 | @staticmethod
 | on_pull_request_opened(github_api: GithubAPI, pull_request: PullRequest)
```

Function that runs when a pull request is opened
This is triggered by the action

**Arguments**:

- `github_api` _GithubAPI_ - Wrapper object for interfacing
  with github
- `pull_request` _PullRequest_ - Full PR object from
  github API

<a name="snake_charmer.api.API.on_pull_request_labeled"></a>
### on\_pull\_request\_labeled

```python
 | @staticmethod
 | on_pull_request_labeled(github_api: GithubAPI, pull_request: PullRequest, label: Label)
```

Function that runs when a pull request has a label
added

**Arguments**:

- `github_api` _GithubAPI_ - Wrapper object for interfacing
  with github
- `pull_request` _PullRequest_ - Full PR object from
  github API
- `label` _Label_ - the label that was added to the pull request

<a name="snake_charmer.api.API.on_pull_request_unlabeled"></a>
### on\_pull\_request\_unlabeled

```python
 | @staticmethod
 | on_pull_request_unlabeled(github_api: GithubAPI, pull_request: PullRequest, label: Label)
```

Function that runs when a pull request has a label
removed

**Arguments**:

- `github_api` _GithubAPI_ - Wrapper object for interfacing
  with github
- `pull_request` _PullRequest_ - Full PR object from
  github API
- `label` _Label_ - the label that was removed to the pull request

<a name="snake_charmer.api.API.on_pull_request_merged"></a>
### on\_pull\_request\_merged

```python
 | @staticmethod
 | on_pull_request_merged(github_api: GithubAPI, pull_request: PullRequest, token: str)
```

Function that runs when a pull request is merged

**Arguments**:

- `github_api` _GithubAPI_ - Wrapper object for interfacing
  with github
- `pull_request` _PullRequest_ - Full PR object from
  github API

