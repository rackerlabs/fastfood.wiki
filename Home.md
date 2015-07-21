## Cutting a release

#### 1. Create a pull-request to bump the version.

Bump the version number in [`fastfood/__about__.py`](https://github.com/rackerlabs/fastfood/blob/master/fastfood/__about__.py). 

https://github.com/rackerlabs/fastfood/compare

##### Semantic versioning rule(s) of thumb:

Given a version number `MAJOR.MINOR.PATCH`, increment the:

`MAJOR` version when you make incompatible API changes,  
`MINOR` version when you add functionality in a backwards-compatible manner, and  
`PATCH` version when you make backwards-compatible bug fixes.

Go to step 2 once your "bump version" PR is merged into [rackerlabs/fastfood@master](https://github.com/rackerlabs/fastfood/tree/master)

#### 2. Re-pull master to ensure you are publishing the commit that is equivalent to [rackerlabs/fastfood@master](https://github.com/rackerlabs/fastfood/tree/master)

You could verify this by running:

```
$ git ls-remote https://github.com/rackerlabs/fastfood master
$ git rev-parse HEAD
```

And making sure that the commit hashes are the same.


#### 3. Run the `upload` command thru `setup.py` and publish a source distribution and a universal wheel

You need to be a maintainer of fastfood on PyPI with your `~/.pypirc` configured in order to run the following command:

```
$ python setup.py sdist bdist_wheel upload
```

#### 4. Create a release through the GitHub UI:

https://github.com/rackerlabs/fastfood/releases/new

Check the `This is a pre-release` box since you will need to edit and verify your release later. Click `Publish release`. This will create the new tag. Prefix the new version tag with a `v`, e.g. `v0.1.9`

#### 5. Generate a changelog

As seen here: https://github.com/rackerlabs/fastfood/releases/tag/v0.1.7

Run these commands to generate the changelog:

```
$ git fetch --all --tags
$ git checkout <new_version_tag>
$ git log --date=short --no-color \
    --pretty=format:'%h :heavy_minus_sign: %s :small_blue_diamond: %an' \
    <previous_version_tag>..HEAD
```

#### 6. Go back to the release you published at https://github.com/rackerlabs/fastfood/releases and paste the changelog into the release description.

The previous published release through GitHub was a "pre-release" if you checked the box, so change this to a final release once you have verified that you can install the latest version by running

```
$ pip install -U fastfood
$ fastfood --version
$ fastfood --latest
```