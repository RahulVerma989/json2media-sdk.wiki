Welcome to the "Guides & Tutorials" section of the JSON2Media API documentation. Here, we'll dive deep into the various features and capabilities of the API, ensuring you have all the knowledge you need to create stunning media assets.

## Using Templates

Currently, the API v1 does not support using predefined templates. This means that every media asset you generate will be based on the specific JSON structure you provide in your request. While this offers a high degree of flexibility, it also means that you'll need to define every aspect of your design.

## Using Unsplash as an Image Source

* **Initialize Your Request:** Start by creating a JSON request for your media. This will include properties like `width`, `height`, `backgroundColor`, and an `elements` array.
* **Add an Image Element:** Within the elements array, add an object for the image you want to fetch. Set its type to "image".
* **Use imageQuery:** Specify the `imageQuery` property within the image object. This is the search term or query you want to use to fetch an image from Unsplash. For example, "sunset" or "cityscape" or "children playing in garden".
* **Set imageSource to Unsplash:** By default, the `imageSource` is set to 'unsplash'. However, to be explicit, you can set the `imageSource` property to "unsplash".
* **Send the Request:** Once your JSON request is set up, send it to the API endpoint to receive your media with the desired Unsplash image.

Sample Request: 
```json
{
    "width": 1080,
    "height": 1080,
    "aspectRatio": "1:1",
    "outputMediaExtension": "png",
    "backgroundColor": "#000000",
    "elements": [
        {
            "type": "image",
            "imageQuery": "city dusk",
            "imageSource": "unsplash",
            "position": {
                "vertical": "center",
                "horizontal": "center"
            }
        },
        {
            "type": "text",
            "text": "City Dreams",
            "fontSize": 48,
            "color": "#ffffffaa",
            "fontFamily": {
                "name": "poppins",
                "url": null
            },
            "bold": true,
            "position": {
                "vertical": "top",
                "horizontal": "center"
            },
            "padding": {
                "top": 40
            }
        },
        {
            "type": "text",
            "text": "\"Where dreams take flight.\"",
            "fontSize": 32,
            "color": "#ffffffaa",
            "fontFamily": {
                "name": "poppins",
                "url": null
            },
            "italic": true,
            "position": {
                "vertical": "center",
                "horizontal": "center"
            }
        }
    ]
}
```

API Response:
```json
{
    "mediaUrl": "https://json2media.com/uploads/651041f8dccb3.png"
}
```

Output Image:

![651041f8dccb3](https://github.com/RahulVerma989/json2media-sdk/assets/48805821/cec2fb49-a6c7-49d0-b1b7-5dc61104dd49)


## Customizing Media Output

The API v1 supports two output media extensions: `png` and `jpeg`. This allows you to choose the format that best suits your needs.

**Example**:
To specify the output format, include the `outputMediaExtension` property in your JSON request:

```json
{
    "outputMediaExtension": "png",
    ...
}
```

## Best Practices

1. **Define Clear Dimensions**: Always specify the width and height for your media asset to ensure consistent sizing.
2. **Utilize Google Fonts**: With the entire Google Fonts library at your disposal, experiment with different fonts to find the perfect match for your design.
3. **Optimize for Readability**: When overlaying text on images, ensure there's enough contrast between the text and the background.
4. **Test Different Aspect Ratios**: Depending on where you'll use the media asset (e.g., Instagram, Facebook, website), try different aspect ratios to find the best fit.

## Advanced Use Cases

**Creating a Watermarked Image**:

Suppose you want to create an image with a watermark for branding purposes. Here's how you can achieve this:

```json
{
    "aspectRatio": "16:9",
    "width": "1920",
    "backgroundColor": "#ffffffff",
    "outputMediaExtension": "png",
    "elements":[
        {
            "url": "https://images.unsplash.com/photo-1547891654-e66ed7ebb968?ixlib=rb-4.0.3&ixid=M3wxMjA3fDB8MHxwaG90by1wYWdlfHx8fGVufDB8fHx8fA%3D%3D&auto=format&fit=crop&w=3270&q=80",
            "type": "image",
            "width": "1920",
            "position":{
                "vertical": "center",
                "horizontal": "center"
            }
        },
        {
            "type": "text",
            "text": "© MyBrand 2023",
            "color": "#ffffff80",
            "backgroundColor": "#00000040",
            "position": {
                "vertical": "bottom",
                "horizontal": "right"
            },
            "fontSize": "20",
            "fontFamily": {
                "name": "Lobster"
            },
            "padding": {
                "bottom": "10",
                "right": "10"
            }
        }
    ]
}
```
API Response:
```json
{
    "mediaUrl": "https://json2media.com/uploads/6509e3e525421.png"
}
```
Generated Media:
![json2media api v1 sample output](https://github.com/RahulVerma989/json2media/assets/48805821/dbad15db-48df-4877-9aff-2059c7ac515e)

In this example, we're overlaying a semi-transparent watermark on the bottom right corner of an image. The watermark text is "© MyBrand 2023", and it's styled with a white color and a slight black background for better visibility.

**Using Custom Fonts**:

While the API v1 supports all Google Fonts, you might want to use a specific font for branding or design purposes. Here's how:

1. Choose a font from the [Google Fonts library](https://fonts.google.com/).
2. In your JSON request, specify the font name in the `fontFamily` property.

**Example**:

```json
{
    "elements":[
        {
            "type": "text",
            "text": "Hello, World!",
            "fontFamily": {
                "name": "Lobster"
            }
        }
    ]
}
```
API Response:
```json
{
    "mediaUrl": "https://json2media.com/uploads/6509e5e0ee4fb.png"
}
```
Generated Media:

![image](https://github.com/RahulVerma989/json2media/assets/48805821/04750ad8-5b6a-4c4f-995a-7b9e5fdba233)

In this example, we're using the "Lobster" font from Google Fonts to render the text "Hello, World!".

We hope this guide provides a comprehensive understanding of the JSON2Media API v1. By following these tutorials and examples, you'll be well-equipped to create stunning media assets tailored to your needs.