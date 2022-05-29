This assumes that the code is all already written and you need only to change the database to include your pipeline!

1. Log into theia.zooniverse.org/admin with admin credentials.
2. Click on "Projects." Add the new project id, and give it a name. Anyone who uses theia will be able to select this project and pipeline from the Imagery Request dropdown, but only people who are logged in with Panoptes social auth and who are authorized contributors to the project in panoptes will be able to successfully upload images.
3. Click on "Api" at the top of the page and then click on "Pipelines." Create a new pipeline with a representative name and assign it in the dropdown to your new project.
4. Click on "Api" at the top of the page and then click on "Pipeline Stages." Add the stages here that your new pipeline requires. I highly recommend looking at examples of other Pipeline stages if you are not familiar with these. The important fields are:
- Sort order: which step of the pipeline is this? They start at 1, not zero.
- operation: the quaified name of the operation in theia to run. Example: `panoptes_operations.upload_subject`.
- select images: the channels to use for the operation. Usually green, blue, and red.
- Config: any additional options for this operation. If there are none, this field has to be `{}`. An example of the kind of config we use here is `{"include_metadata": true}` for the `upload_subject` operation.
- Pipeline: Assign the stage to the new pipeline you created in step 3.

You now have a complete pipeline that you can test!