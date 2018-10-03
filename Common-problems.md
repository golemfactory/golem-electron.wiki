# Build and tests

These are the common problems while building packages. 

## Windows

### Sha3 cannot detect python executable

#### Symptoms
While running npm install an error is returned with information that sha3 cannot find python executable (and points to python3 location). 

#### Description
Web3 packages required python2 version and it has to be added to path

#### Resolution
- run terminal with administrator privilages
- type `npm --add-python-to-path=’true’ install --global --production windows-build-tools`

#### Found
20 Sep 2018 
