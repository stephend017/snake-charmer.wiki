# Table of Contents

* [snake\_charmer.github\_api](#snake_charmer.github_api)
  * [GithubAPI](#snake_charmer.github_api.GithubAPI)
    * [setup\_labels](#snake_charmer.github_api.GithubAPI.setup_labels)
    * [load\_setup\_py\_file](#snake_charmer.github_api.GithubAPI.load_setup_py_file)
    * [update\_setup\_py\_file](#snake_charmer.github_api.GithubAPI.update_setup_py_file)
    * [push\_setup\_py\_file](#snake_charmer.github_api.GithubAPI.push_setup_py_file)
    * [create\_release](#snake_charmer.github_api.GithubAPI.create_release)

<a name="snake_charmer.github_api"></a>
# snake\_charmer.github\_api

<a name="snake_charmer.github_api.GithubAPI"></a>
## GithubAPI

```python
class GithubAPI()
```

API for interfacing with a singular repo

<a name="snake_charmer.github_api.GithubAPI.setup_labels"></a>
#### setup\_labels

```python
 | setup_labels() -> bool
```

function to setup labels for the repo to correctly
interface with this action

**Returns**:

- `bool` - True if a label was added, false otherwise

<a name="snake_charmer.github_api.GithubAPI.load_setup_py_file"></a>
#### load\_setup\_py\_file

```python
 | load_setup_py_file(pr_ref: str)
```

function to load the setup.py file from the calling
repo

**Arguments**:

- `pr_ref` _str_ - The ref of the branch to load the
  setup.py file from

<a name="snake_charmer.github_api.GithubAPI.update_setup_py_file"></a>
#### update\_setup\_py\_file

```python
 | update_setup_py_file(version_type: VersionType, increment: bool = True)
```

Updates the setup.py file currently loaded

**Arguments**:

- `version_type` _VersionType_ - which type of version to
  update. (major, minor, revision)
- `increment` _bool_ - increases the version if set to
  true, decreases otherwise

<a name="snake_charmer.github_api.GithubAPI.push_setup_py_file"></a>
#### push\_setup\_py\_file

```python
 | push_setup_py_file(number: int)
```

function which force pushes the updated setup.py file
to a given pull request

**Arguments**:

- `number` _int_ - the number of the pull request being pushed to

<a name="snake_charmer.github_api.GithubAPI.create_release"></a>
#### create\_release

```python
 | create_release(ref: str, is_beta: bool = False, is_alpha: bool = False)
```

Creates a release for the given branch

**Arguments**:

- `ref` _str_ - the branch to create a release for
- `is_beta` _bool_ - True if the release is beta, False otherwise
- `is_alpha` _bool_ - True if the release is alpha, False otherwise

