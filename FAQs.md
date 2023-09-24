#### **1. What is JSON2Media?**

JSON2Media is an API service that allows you to generate media, such as images, by sending a structured JSON request. This enables developers to dynamically create media content without manual intervention.

---

#### **2. How do I start using JSON2Media?**

To start using JSON2Media, send a POST request to `https://json2media.com/v1/` with a properly structured JSON payload. The API will process your request and return a URL pointing to the generated media.

---

#### **3. Is JSON2Media free to use?**

Yes, JSON2Media is currently free to use. However, there is a rate limit of 10 requests per 60 seconds for all users to ensure fair usage.

---

#### **4. What output formats does JSON2Media support?**

As of version v1, JSON2Media supports `png` and `jpeg` as output media extensions.

---

#### **5. Can I use custom fonts with JSON2Media?**

Currently, JSON2Media supports all Google Fonts. You can specify the font you want to use in the `fontFamily` property of your JSON request.

---

#### **6. I received an error message. What should I do?**

If you receive an error message, first check the structure of your JSON request to ensure it's correctly formatted. If you're still facing issues, refer to the [Understanding API Responses](https://github.com/RahulVerma989/json2media-sdk/wiki/Getting-Started#understanding-api-responses) section on the [Getting Started](https://github.com/RahulVerma989/json2media-sdk/wiki/Getting-Started) page for more details on error messages.

---

#### **7. How can I avoid hitting the rate limit?**

To avoid hitting the rate limit, ensure you're making no more than 10 requests per 60 seconds. If you have a use case that requires more frequent requests, consider reaching out to the JSON2Media team for potential solutions.

---

#### **8. Are there any predefined templates I can use?**

As of version v1, JSON2Media does not support using predefined templates. You have the flexibility to structure your JSON request as needed to generate custom media.

---

#### **9. Can I integrate JSON2Media with my web application?**

Absolutely! You can integrate JSON2Media with any application that can make HTTP requests. We provide integration examples for various languages, including PHP, JavaScript, Python, and more.

---

#### **10. How do I use the Unsplash integration?**

To use the Unsplash integration, simply set the `imageSource` property to "unsplash" in your image element and provide a search term or query using the `imageQuery` property. The API will fetch a relevant image from Unsplash based on your query. Please follow our guide [Using Unsplash as an Image Source](https://github.com/RahulVerma989/json2media-sdk/wiki/Guides-&-Tutorials#using-unsplash-as-an-image-source) in depth understanding.

---

#### **11. What are the imageQuery and imageSource properties?**

The `imageQuery` property allows you to specify a search term or query to fetch an image from a specified source. The `imageSource` property determines from which source the image should be fetched. Currently, the default and primary source available is [Unsplash](https://unsplash.com/). Please follow our [Guides & Tutorials](https://github.com/RahulVerma989/json2media-sdk/wiki/Guides-&-Tutorials) for better understanding.

---

#### **12. How has the text box rendering been improved?**

The text box rendering has seen several enhancements. These include the ability to add adaptive backgrounds to ensure text readability, improved padding options for design flexibility, a wider range of typography choices with new font integrations, and precise positioning options for perfect alignment.

---

#### **13. I have a feature request or found a bug. How can I report it?**

We value feedback from our users. If you have a feature request or found a bug, please reach out to us through the [Report an Issue](https://github.com/RahulVerma989/json2media-sdk/wiki/Support-&-Community#report-an-issue) section or join our community forum to discuss.

---

We hope these FAQs address most of your queries. If you have further questions, feel free to reach out to our support team or join our community forum for more detailed discussions.