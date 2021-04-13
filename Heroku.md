Project uses [heroku](https://www.heroku.com/home). 

It uses [Procfile](https://devcenter.heroku.com/articles/procfile) with [worker process type](https://devcenter.heroku.com/articles/process-model)

## Deploy 
1. Create Procfile
   ```bash
   echo worker: run_command >> Procfile
   ```
2. Add  golang heroku directive to the go.mod (go ${version} section)
   ```text
   module your_module

   // +heroku goVersion go1.16
   go 1.16
   ---
   ```
3. Push code to the heroku
   ```bash
   git push heroku master
   ```
4. Scale the dyno worker
   ```bash
   heroku ps:scale worker=1
   ```

## Usefull commands

* current status
  ```bash
  heroku ps
  ```
* config vars (**do not demonstrate**)
  ```bash
  heroku config
  ```
* local startup (for testing)
  ```bash
  heroku local -e ${ENV.FILE.PATH}
  ```
* print actual logs
  ```bash
  heroku logs --tail
  ```
