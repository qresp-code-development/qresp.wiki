# Contribute to the code

- Clone the repository
```bash
$ git clone https://github.com/qresp-code-development/qresp.git
$ cd qresp
$ pip3 install pre-commit
$ pre-commit install
```
- Checkout a new `featureX` branch 
```bash
$ git checkout -b featureX
```
- Add and commit modifications 
```bash 
$ git add `<modified_file>`
$ pre-commit run 
$ git commit -m "<message>"
$ git push
``` 
