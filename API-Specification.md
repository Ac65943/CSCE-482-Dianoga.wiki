# API

The api runs from a django web application at [capstone](www.capstone.murtazahakimi.com)

## Usage

To test the api run the following:

```bash
curl -v -F "file=@/path/to/image.jpg/" capstone.murtazahakimi.com/predict/
```

This will return a json result that gives the confidence for each category the model recognizes:

```json
{
    "id": 46,
    "file": "/media/predict/paper128_UyItDrJ.jpg",
    "prediction": [
        [
            "plastic",
            37.536439299583435
        ],
        [
            "glass",
            36.235907673835754
        ],
        [
            "paper",
            10.272811353206635
        ],
        [
            "metal",
            9.581959247589111
        ],
        [
            "trash",
            3.3264007419347763
        ]
    ]
}
```