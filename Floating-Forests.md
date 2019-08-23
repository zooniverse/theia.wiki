The Floating Forests development `Pipeline` follows (with `PipelineStage`s inlined for clarity; note that I can't promise this is valid JSON):

```json
     {
      "type": "Pipeline",
      "id": "1",
      "attributes": {
        "name": "First Pipeline",
        "workflow_id": null,
        "multiple_subject_sets": true,
        "subject_set_id": null
      },
      "relationships": {
        "pipeline_stages": {
          "data": [
            {
              "type": "PipelineStage",
              "id": "2",
              "attributes": {
                  "sort_order": 1,
                  "output_format": null,
                  "operation": "image_operations.remap_image",
                  "select_images": [
                      "swir-1",
                      "nir",
                      "blue"
                  ],
                  "config": {}
              },
            },
            {
              "type": "PipelineStage",
              "id": "3",
              "attributes": {
                  "sort_order": 2,
                  "output_format": "png",
                  "operation": "image_operations.resize_image",
                  "select_images": [
                      "swir-1",
                      "nir",
                      "blue"
                  ],
                  "config": {
                      "width": 3000,
                      "height": 3000
                  }
              },
            },
            {
              "type": "PipelineStage",
              "id": "4",
              "attributes": {
                  "sort_order": 3,
                  "output_format": "png",
                  "operation": "image_operations.compose_images",
                  "select_images": [
                      "swir-1",
                      "nir",
                      "blue"
                  ],
                  "config": {
                      "red": "swir-1",
                      "blue": "blue",
                      "green": "nir",
                      "filename": "composite"
                  }
              },
            },
            {
              "type": "PipelineStage",
              "id": "6"
            },
            {
              "type": "PipelineStage",
              "id": "8"
            },
            {
              "type": "PipelineStage",
              "id": "5"
            }
          ]
        }
```