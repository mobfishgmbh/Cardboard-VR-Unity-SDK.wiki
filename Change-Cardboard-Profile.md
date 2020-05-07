
## Basic

There are 2 ways to change cardboard profile, one is through QR Code scan feature, the other is set url in script.

## Camera QR Code scan

- Camera Usage must be allowed.
- Internet Connection is required for scan result.

## Profile URL

You can call `CardboardManager.SetCardboardProfile(string url)` to set a cardboard profile.

There are multiple form of profile url. For example:

For a qr code like this:   
![qr_viewer_profile](https://user-images.githubusercontent.com/62422880/81271750-cda0c080-904c-11ea-8991-d1f577b34796.png)

The content of this qr code is: wwgc.page.link/jD5MA  
There are multiple redirects when this url is opened:  
* http://google.com/cardboard/cfg?p=Cgxtb2JmaXNoIEdtYkgSEVZpc2l0IG1vYmZpc2gubmV0HZm7Fj0ltvN9PSoQAABIQgAASEIAAEhCAABIQlgANSlcDz06CIJzhj4wKok-UABgAA
* https://www.google.com/cardboard/cfg?p=Cgxtb2JmaXNoIEdtYkgSEVZpc2l0IG1vYmZpc2gubmV0HZm7Fj0ltvN9PSoQAABIQgAASEIAAEhCAABIQlgANSlcDz06CIJzhj4wKok-UABgAA
* https://arvr.google.com/cardboard/download/?p=Cgxtb2JmaXNoIEdtYkgSEVZpc2l0IG1vYmZpc2gubmV0HZm7Fj0ltvN9PSoQAABIQgAASEIAAEhCAABIQlgANSlcDz06CIJzhj4wKok-UABgAA

- All form of these urls above are supported.
- Use short url requires internet connection.
- use long url, which contains parameter `p`, doesn't require internet connection, because only the parameter of the url will be used here.
- Actually, with long url, even when url is changed to something else, like `http://gogler.com/...`, as long as the `p` exist, this url can be decoded.