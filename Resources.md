# Resource files #

Resource files (images, videos, etc.) could be placed in a **_res_** folder under the protocol's root folder.

Example:
```
info.json
layout.pug
res
    hello.png
    videos
        world.mp4
...
```

# Resource files in layout #

When setting the _src_ attribute for images, videos, etc., the **`getResUrl`** method should be used.

Example (_layout.png_):
```
img(src="#: getResUrl('hello.png') #"
```

# Resource files in expressions #

When constructing resource urls in expressions' code, the **`heal.client.protocolOperations.getResUrl`** method should be used.

Example:
```
const src = heal.client.protocolOperations.getResUrl(this.protocol, "hello.png");
```

# Waiting for resources to load #

When some resources should be loaded before the protocol becomes visible, the **preloads** attribute in the root (main protocol's) _info.json_ file should be used, together with the **resourceLoaded** binding.

Example (_info.json_):
```
{
	"name": "My protocol",
	"preloads": [ "hello.png" ],
        ...
}
```

Example (_layout.pug_):
```
img(src="#: getResUrl('hello.png') #" data-bind="events: { load: resourceLoaded }")
```