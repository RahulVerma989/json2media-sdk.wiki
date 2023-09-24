## Overview
Version v1 of the JSON2Media API is designed to provide developers with a straightforward way to generate images with text overlays. By sending a structured JSON request, developers can create customized media assets without the need for complex graphic design tools. The API processes the JSON request from top to bottom, ensuring that the generated image matches the specified design.

## Endpoint
- **URL**: `https://json2media.com/v1/`
- **Method**: `POST`
- **Payload**: JSON structure containing image and text properties.
- **Success Response**: 
  ```json
  {
      "mediaUrl": "https://json2media.com/uploads/6509cc6f71b06.png"
  }
  ```
- **Error Response**: 
  ```json
  {
      "error": "An error message"
  }
  ```

## Features

### Container
The container represents the base canvas or background on which all other elements (like images and text) are placed. It has the following properties:

- `width` & `height` define the dimensions of the generated image. Defaults to 1080x1080 pixels.
- `aspectRatio` determines the proportion between the width and height. Default is "1:1".
- `outputMediaExtension` specifies the format of the generated image. Default is "png".
- `backgroundColor` sets the background color of the image. Default is black `#00000000`.

### Image Elements
Image elements allow you to place external images on the container. They come with the following properties:

- `url` is the source URL of the image.
- `imageQuery` is used `imageQuery` to fetch images from [unsplash](https://unsplash.com) based on search terms.
- `imageSource` is used `imageSource` to specify the source of the image (default is 'unsplash'). 
- `position` array determines where the image is placed on the container. By default, images are centered both `vertically` and `horizontally`. Their values can be:
   - `center`,
   - `right`,
   - `left`,
   - `top`,
   - `bottom`,
   - any number whose unit will be `pixels`.
- `width` & `height` defines the dimensions of the image. If not specified, the original dimensions of the image are used.

### Text Elements
Text elements enable you to overlay text on the container or on top of image elements. They have a rich set of properties to customize the appearance:

- `text` is the actual content you want to display.
- `fontSize` is the size of the text. Default value is `16` and the usit is `pixels`.
- `color` & `backgroundColor` defines the text color and the background colors. Defaults are black text with a transparent background.
- `fontFamily` is to choose from a variety of google fonts. Default is "poppins".
- `textDecoration` is to style the text with `underline`, `overline`, and `lineThrough`. Default is "none".
- `position` array determines where the text appears on the container. It has two properties `horizontal` and `vertical`. Their values can be:
   - `center`,
   - `right`,
   - `left`,
   - `top`,
   - `bottom`,
   - any number whose unit will be `pixels`.
- `padding` adjusts the space around the text for better design flexibility.

### Rate Limits
To ensure fair usage and maintain the quality of service, the API imposes a rate limit. Currently, all users can make up to 10 requests every 60 seconds. As the API is entirely free at this stage, this limit applies to everyone.

## Integration
To integrate with the JSON2Media API, developers need to send a POST request to the provided endpoint with the desired JSON structure. The API will then process the request and return a URL pointing to the generated image.

## Sample JSON Request
```json
{
    "aspectRatio": "4:5",
    "width": "1080",
    "backgroundColor": "#000000",
    "outputMediaExtension": "png",
    "elements":[
        {
            "url": "https://images.unsplash.com/photo-1694369892394-47036ceca74a?ixlib=rb-4.0.3&ixid=M3wxMjA3fDB8MHxwaG90by1wYWdlfHx8fGVufDB8fHx8fA%3D%3D&auto=format&fit=crop&w=3270&q=80",
            "type": "image",
            "width": "1080",
            "position":{
                "vertical": "center",
                "horizontal": "center"
            }
        },
        {
            "type": "text",
            "text": "@json2media",
            "color": "#ffffff60",
            "backgroundColor": "#ffffff00",
            "position": {
                "vertical": "100",
                "horizontal": "center"
            },
            "fontSize": "15",
            "fontFamily": {
                "name": "poppins"
            }
        }
    ]
}
```