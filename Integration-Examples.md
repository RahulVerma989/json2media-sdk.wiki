Welcome to the "Integration Examples" section of the JSON2Media API documentation. Here, we'll walk you through integrating the JSON2Media API with various programming languages. By the end of this guide, you'll be able to generate media assets from JSON requests in your preferred language.

### PHP Integration:

PHP is a popular server-side scripting language. To make a request to the JSON2Media API using PHP, you can use the `curl` function.

**Example**:

```php
<?php

$url = "https://json2media.com/v1/";

$data = array(
    "aspectRatio" => "16:9",
    "width" => "1920",
    "backgroundColor" => "#ffffff",
    "outputMediaExtension" => "png",
    "elements" => array(
        array(
            "url" => "https://example.com/my-image.jpg",
            "type" => "image",
            "width" => "1920",
            "position" => array(
                "vertical" => "center",
                "horizontal" => "center"
            )
        )
    )
);

$options = array(
    CURLOPT_URL => $url,
    CURLOPT_RETURNTRANSFER => true,
    CURLOPT_POST => true,
    CURLOPT_POSTFIELDS => json_encode($data),
    CURLOPT_HTTPHEADER => array(
        'Content-Type: application/json'
    )
);

$ch = curl_init();
curl_setopt_array($ch, $options);
$response = curl_exec($ch);

if (!$response) {
    die('Error: "' . curl_error($ch) . '" - Code: ' . curl_errno($ch));
}

echo $response;

curl_close($ch);
?>
```

### JavaScript Integration:

JavaScript is the scripting language of the web. You can use the Fetch API or XMLHttpRequest to make requests to the JSON2Media API.

**Example using Fetch API**:

```javascript
const url = "https://json2media.com/v1/";

const data = {
    aspectRatio: "16:9",
    width: "1920",
    backgroundColor: "#ffffff",
    outputMediaExtension: "png",
    elements: [
        {
            url: "https://example.com/my-image.jpg",
            type: "image",
            width: "1920",
            position: {
                vertical: "center",
                horizontal: "center"
            }
        }
    ]
};

fetch(url, {
    method: 'POST',
    headers: {
        'Content-Type': 'application/json'
    },
    body: JSON.stringify(data)
})
.then(response => response.json())
.then(data => console.log(data))
.catch(error => console.error('Error:', error));
```

### Python Integration:

Python is a versatile language known for its simplicity. You can use the `requests` library to make API requests in Python.

**Example**:

```python
import requests
import json

url = "https://json2media.com/v1/"

data = {
    "aspectRatio": "16:9",
    "width": "1920",
    "backgroundColor": "#ffffff",
    "outputMediaExtension": "png",
    "elements": [
        {
            "url": "https://example.com/my-image.jpg",
            "type": "image",
            "width": "1920",
            "position": {
                "vertical": "center",
                "horizontal": "center"
            }
        }
    ]
}

headers = {
    'Content-Type': 'application/json'
}

response = requests.post(url, data=json.dumps(data), headers=headers)

print(response.json())
```

**Note**: Ensure you have the `requests` library installed using `pip install requests`.

### Node.js Integration:

Node.js is a server-side JavaScript runtime. For making HTTP requests in Node.js, one of the popular libraries is `axios`. Here's how you can integrate the JSON2Media API using `axios` in Node.js:

**Example**:

```javascript
const axios = require('axios');

const url = "https://json2media.com/v1/";

const data = {
    aspectRatio: "16:9",
    width: "1920",
    backgroundColor: "#ffffff",
    outputMediaExtension: "png",
    elements: [
        {
            url: "https://example.com/my-image.jpg",
            type: "image",
            width: "1920",
            position: {
                vertical: "center",
                horizontal: "center"
            }
        }
    ]
};

axios.post(url, data, {
    headers: {
        'Content-Type': 'application/json'
    }
})
.then(response => {
    console.log(response.data);
})
.catch(error => {
    console.error('Error:', error);
});
```

**Note**: Before using the above code, ensure you have `axios` installed in your Node.js project using `npm install axios`.

---

These are just a few examples of how you can integrate the JSON2Media API with different programming languages. The key is to make a POST request to the API endpoint with the appropriate JSON structure. Once you've set up the integration, you can easily generate media assets on-the-fly, tailored to your specific requirements.