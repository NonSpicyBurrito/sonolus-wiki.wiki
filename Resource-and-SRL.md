Resource
===

Resource related topics.


Resource
---

A resource is a file of which Sonolus can understand and use to dynamically change its appearance and behavior.\
For example a level's cover image, an engine's configuration, a skin's texture, etc.

Each resource has a type (for example "LevelCover") and a hash. Type together with hash uniquely identifies a resource.\
Hash is calculated using SHA1 on the resource file.

JSON resources are stored with GZip compression.


SRL
---

**SRL** (Sonolus Resource Locator) is used in server endpoints in order for Sonolus to locate a resource.\
**SRL** takes the form of:
```javascript
{
    "type": "LevelCover",
    "hash": "...",
    "url": "https://..."
}
```
At least one of ``hash`` and ``url`` needs to be provided, and recommend both where possible.\
If ``url`` starts with character ``/``, it will be treated as relative path to server address.


Loading
---

Sonolus will load a resource from **SRL** following this logic:


#### Step 1

If ``hash`` is provided, Sonolus will look in local repository for the exact resource file identified by the type and hash.

If exists, it is used.


#### Step 2

If ``url`` is provided, Sonolus will look in cache to check if that specific ``url`` has been cached.

If exists, hasn't expired, and **always revalidate** is not turned on, the cached resource file is used.\
If exists but expired or **always revalidate** is turned on, a HTTP ``HEAD`` request is sent to the ``url`` confirm with server that it is still valid using ``Last-Modified`` or ``ETag``. If confirmed still valid, the cached resource file is used.


#### Step 3

Sonolus will send a ``GET`` request to the ``url`` to download the resource, hash it, save it to local repository, and cache it for 1 day.