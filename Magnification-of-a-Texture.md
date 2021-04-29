**This example is done using an 8x8 image as texture**


Before magnification:

<img width="339" alt="Screen Shot 2021-04-29 at 15 37 37" src="https://user-images.githubusercontent.com/4640571/116615503-004c6480-a901-11eb-8a40-31302b3702c3.png">

After magnification (`colorTexture.magFilter = THREE.NearestFilter`):

<img width="418" alt="Screen Shot 2021-04-29 at 15 37 51" src="https://user-images.githubusercontent.com/4640571/116615572-1c500600-a901-11eb-9d4b-56165171549f.png">

Example with minecraft diamond block:

<img width="324" alt="Screen Shot 2021-04-29 at 15 41 23" src="https://user-images.githubusercontent.com/4640571/116615802-6cc76380-a901-11eb-8624-de3716f01c9f.png">

<img width="321" alt="Screen Shot 2021-04-29 at 15 41 10" src="https://user-images.githubusercontent.com/4640571/116615815-705aea80-a901-11eb-9720-39f744bc8431.png">

## The default behavior

Default `magFilter` is LinearFilter:
```javascript
colorTexture.magFilter = THREE.LinearFilter
```
