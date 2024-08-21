# Workflow endpoint of the Processing Server

This pad contains instructions regarding the usage of the workflow endpoint of the Processing Server.

### Step 1: Prepare a workflow file in ocrd process format

<details>
 <summary> An example <b>workflow.txt</b> file: </summary>
    
```yml
cis-ocropy-binarize -I DEFAULT -O OCR-D-BINPAGE -P dpi 300
anybaseocr-crop -I OCR-D-BINPAGE -O OCR-D-SEG-PAGE-ANYOCR -P dpi 300
cis-ocropy-denoise -I OCR-D-SEG-PAGE-ANYOCR -O OCR-D-DENOISE-OCROPY -P dpi 300
cis-ocropy-deskew -I OCR-D-DENOISE-OCROPY -O OCR-D-DESKEW-OCROPY -P level-of-operation page
tesserocr-segment-region -I OCR-D-DESKEW-OCROPY -O OCR-D-SEG-BLOCK-TESSERACT -P padding 5.0 -P find_tables false -P dpi 300
segment-repair -I OCR-D-SEG-BLOCK-TESSERACT -O OCR-D-SEGMENT-REPAIR -P plausibilize true -P plausibilize_merge_min_overlap 0.7
cis-ocropy-clip -I OCR-D-SEGMENT-REPAIR -O OCR-D-CLIP
cis-ocropy-segment -I OCR-D-CLIP -O OCR-D-SEGMENT-OCROPY -P dpi 300
cis-ocropy-dewarp -I OCR-D-SEGMENT-OCROPY -O OCR-D-DEWARP
tesserocr-recognize -I OCR-D-DEWARP -O OCR-D-OCR -P model Fraktur
```

</details>

Do not forget to update your `$PATH` environment variable to contain the path to your `venv/bin` folder where you have your ocrd processor executables.

Make sure that the first input file group in the workflow matches the file group in the workspace you are providing.

### Step 2: Deploy the Processing Server, RabbitMQ Server, and MongoDB:

You can and should deploy the RabbitMQ Server and MongoDB separately from the Processing Server. This is the most up-to-date way. However, since it is more convenient for testing purposes, the deployment of the RabbitMQ and MongoDB can still be done through the Processing Server config file which triggers a docker container for each of them. This will not be possible in the future.

#### 2.1 Create a Processing Server config file

<details>
 <summary>An example processing server yml config file:</summary>
    
```yml
process_queue:
  address: localhost
  port: 5672
  credentials:
    username: mm-test
    password: mm-test
  ssh:
    username: mm
    path_to_privkey: /home/mm/.ssh/cloud.key
  skip_deployment: false
database:
  address: localhost
  port: 27018
  credentials:
    username: admin
    password: admin
  ssh:
    username: mm
    path_to_privkey: /home/mm/.ssh/cloud.key
  skip_deployment: false
hosts:
  - address: localhost
    username: mm
    path_to_privkey: /home/mm/.ssh/cloud.key
    workers:
      - name: ocrd-cis-ocropy-binarize
        number_of_instance: 2
        deploy_type: native
      - name: ocrd-anybaseocr-crop
        number_of_instance: 2
        deploy_type: native
      - name: ocrd-cis-ocropy-denoise
        number_of_instance: 2
        deploy_type: native
      - name: ocrd-cis-ocropy-deskew
        number_of_instance: 2
        deploy_type: native
      - name: ocrd-tesserocr-segment-region
        number_of_instance: 2
        deploy_type: native
      - name: ocrd-segment-repair
        number_of_instance: 2
        deploy_type: native
      - name: ocrd-cis-ocropy-clip
        number_of_instance: 2
        deploy_type: native
      - name: ocrd-cis-ocropy-segment
        number_of_instance: 2
        deploy_type: native
      - name: ocrd-cis-ocropy-dewarp
        number_of_instance: 2
        deploy_type: native
      - name: ocrd-tesserocr-recognize
        number_of_instance: 2
        deploy_type: native
```
</details>

In case you have deployed the RabbitMQ Server and MongoDB on your own, then set the `skip_deployment` fields in the config file to <b>`true`</b>. Then adapt the `process_queue` and `database` related fields appropriately to configure the `address`, `port`, `credentials`, and `ssh`.

The config file deployes 2 instances of each OCR-D processor that would be required to execute the workflow from <b>Step 1</b>.

#### 2.2 Start the Processing Server
```
ocrd network processing-server /path/to/config.yml --address "localhost:8080"
```

If everything works as expected, the last lines of the output you should see are:
```
INFO:     Started server process [77386]
INFO:     Waiting for application startup.
INFO:     Application startup complete.
INFO:     Uvicorn running on http://localhost:8080 (Press CTRL+C to quit)
```

### Step 3: Submit a workflow request to the Processing Server
Example bash: 
```
#!/usr/bin/bash

SERVER_ENDPOINT=localhost:8080/workflow/run
METS_PATH=/path/to/mets.xml
WORKFLOW_PATH=/path/to/workflow.txt

curl -v -X POST "$SERVER_ENDPOINT?mets_path=$METS_PATH&page_wise=True" \
-H "Content-type: multipart/form-data" \
-F "workflow=@$WORKFLOW_PATH"
```

Adapt the `SERVER_ENDPOINT`, `METS_PATH` and `WORKFLOW_PATH` appropriately.

If you want to process only a subdomain of pages then adapt the POST request by adding `&page_id=PHYS_0007..PHYS_0014`

The response will contain a job id. That job id can then be used to check the state of the workflow, use the endpoint: `localhost:8080/workflow/{workflow_job_id}`. The output looks like:
```sh
{"ocrd-olena-binarize":{"SUCCESS":25},
"ocrd-anybaseocr-crop":{"SUCCESS":24,"FAILED":1},
"ocrd-cis-ocropy-denoise":{"SUCCESS":24,"CANCELLED":1},
"ocrd-cis-ocropy-deskew":{"SUCCESS":24,"CANCELLED":1},
"ocrd-tesserocr-segment-region":{"SUCCESS":24,"CANCELLED":1},
"ocrd-segment-repair":{"SUCCESS":24,"CANCELLED":1},
"ocrd-cis-ocropy-clip":{"SUCCESS":24,"CANCELLED":1},
"ocrd-cis-ocropy-segment":{"SUCCESS":24,"CANCELLED":1},
"ocrd-cis-ocropy-dewarp":{"SUCCESS":24,"CANCELLED":1},
"ocrd-tesserocr-recognize":{"SUCCESS":24,"CANCELLED":1},
"failed-processor-tasks":{"ocrd-anybaseocr-crop":[{"job_id":"64c73535-bbb9-4595-bfc8-7b84b3dd94e7","page_id":"PHYS_0005"}]}}
```

The output shows that the page 5 has failed, and hence, the other chained processor jobs were cancelled. To check the log of the failed processing job, use the endpoint: 
`localhost:8080/processor/log/{job_id}`, i.e., 
`localhost:8080/processor/log/64c73535-bbb9-4595-bfc8-7b84b3dd94e7` in the example case, which returns:
```sh
10:29:54.203 DEBUG ocrd.processor.helpers.run_processor - Running processor <class 'ocrd_anybaseocr.cli.ocrd_anybaseocr_cropping.OcrdAnybaseocrCropper'>
10:29:54.203 DEBUG ocrd.processor.helpers.run_processor - Processor instance <ocrd_anybaseocr.cli.ocrd_anybaseocr_cropping.OcrdAnybaseocrCropper object at 0x7f546eae5e10> (ocrd-anybaseocr-crop v1.8.2 doing preprocessing/optimization/cropping)
10:29:54.203 DEBUG ocrd.mets_client[/tmp/ocrd_network_sockets/_home_mm_Desktop_ocrd_network_files_example_ws2_data_mets_xml.sock] - find_files({'mimetype': None, 'page_id': 'PHYS_0005', 'file_grp': 'OCR-D-BINPAGE'})
10:29:54.206 ERROR ocrd.processor.helpers.run_processor - Failure in processor 'ocrd-anybaseocr-crop'
Traceback (most recent call last):
  File "/home/mm/Desktop/core/ocrd/ocrd/processor/helpers.py", line 131, in run_processor
    processor.process()
  File "/home/mm/venv37-ocrd/lib/python3.7/site-packages/ocrd_anybaseocr/cli/ocrd_anybaseocr_cropping.py", line 763, in process
    for (n, input_file) in enumerate(self.input_files):
  File "/home/mm/Desktop/core/ocrd/ocrd/processor/base.py", line 291, in input_files
    ret = self.zip_input_files(mimetype=None, on_error='abort')
  File "/home/mm/Desktop/core/ocrd/ocrd/processor/base.py", line 359, in zip_input_files
    raise ValueError(msg)
ValueError: Could not find any files for --page-id PHYS_0005 - compare 'PHYS_0005' with the output of 'orcd workspace list-page'.
```

After the error for that specific page is resolved, simply a single processing job just for that page could be submitted through the `/processor/run/{processor_name}` endpoint.

### Remarks
- The default logging of modules is in `/tmp/ocrd_network_logs`. 
