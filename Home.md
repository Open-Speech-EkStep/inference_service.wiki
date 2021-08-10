Welcome to the inference_service_wrapper wiki!

To add a new language:

Step 1(To add it in the model server):
  1. Go to the respective vm/server.
  2. Download the model to a folder.
  3. Give the folder path to the model_config.json ( eg:For english {'en': '/home/models/english.pt'} )
  4. To stop the running python server, do the following:
    * `pgrep -a python` to check if the python server is running.
    * `pkill -9 python`
  5. If conda environment is used, activate the respective conda environment. (eg: conda activate fairseq2)
  6. To restart python server, Run the following command from the project root - `nohup python realtime_inference_service.py &`

Step 2(To add it the UI):
  1. Go to vm/server where inference-client-website folder is deployed.
  2. In the ip_language_map.json, add the newly added language code to the respective ip of the vm deployed in the previous step.
  3. In the language_details.json, add the newly added language details to the list. (eg: [ {"id":"indian-english", "code":"en-IN", "name": "English (IN)"}] )
  4. To restart the client server, do the following:
      * Run `pm2 list` to view the running services.
      * If `client` is already present, run `pm2 restart client`.
      * If `client` is not present, run `pm2 start client.js`
