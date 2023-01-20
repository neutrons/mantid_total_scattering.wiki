## CI/CD

> The deployment on analysis clusters is conducted through Ansible playbooks [mantidtotalscattering.yml](https://code.ornl.gov/sns-hfir-scse/infrastructure/neutrons-devops/-/blob/main/playbooks/conda/files/mantidtotalscattering.yml) and [mantidtotalscattering-dev.yml](https://code.ornl.gov/sns-hfir-scse/infrastructure/neutrons-devops/-/blob/main/playbooks/conda/files/mantidtotalscattering-dev.yml)

- Certain version combo of `tox`, `tox-conda` and `tox-gh-actions` does not work together -- `tox` and `tox-conda` packages are installed with `conda` while `tox-gh-actions` is installed using `pip`. This is something we need to pay attention to in the future, but for the moment, the following version combo does work properly,

    ```
    tox => 3.27.1
    tox-conda => 0.10.1
    tox-gh-actions => 2.12.0
    ```

    > The version of `tox` and `tox-conda` can be specified [here](https://github.com/neutrons/mantid_total_scattering/blob/58ac962c5ef7bcc6f0a43c3b64b940f3f05590c2/requirements-dev.txt#L5-L6) while the version of `tox-gh-actions` is specified [here](https://github.com/neutrons/mantid_total_scattering/blob/next/.github/workflows/actions.yml#L35). However, it seems that the `requirements-dev.txt` file will also be used at another separate stage of `tox` which will then read the `requirements-dev.txt` file and install all packages using `pip`. In this case, the installation will fail since `pip` cannot read the version definition like this `tox=3.27.1`. For the moment, it seems that specifying `tox-gh-actions` version in the github action YAML file is enough for solving all the version conflict issue.

    > Refer to the link [here](https://github.com/neutrons/mantid_total_scattering/actions/runs/3968550016/jobs/6801858508#step:5:41) for a typical error msg when it is not working with this regard.