add 'node_modules' to .gitignore file

```json
machine@machine:~/tab-tracker-master$ git rm -r ./server/node_modules
machine@machine:~/tab-tracker-master$ git commit -m 'Remove the now ignored directory node_modules'
machine@machine:~/tab-tracker-master$ git push origin master