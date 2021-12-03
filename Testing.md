Run tests via `pytest tests`

## Selenium version problems

You need to fix versions if you see an error like
```
E       selenium.common.exceptions.SessionNotCreatedException: Message: session not created: This version of ChromeDriver only supports Chrome version 95
E       Current browser version is 81.0.4044.122 with binary path /usr/bin/google-chrome
```
In the case of chromeDriver, you can follow the instructions on https://sites.google.com/chromium.org/driver/downloads/version-selection
First check the version you need via a URL like https://chromedriver.storage.googleapis.com/LATEST_RELEASE_81 (the 81 refers to the major version of chrome that you have). In this case the web API told me to use chromDriver version 81.0.4044.138.
Then go to https://chromedriver.storage.googleapis.com/index.html?path=81.0.4044.138/ and download the file that corresponds to your platform (mine is linux).
Then save/move that chromedriver file to PeakLearner/venv/bin and deactivate/reactivate the venv. 

## How to run only some tests?
```shell
py.test tests_directory/foo.py tests_directory/bar.py -k 'test_001 or test_some_other_test'
```