---
title: Get, Post or Send? HttpClient in AL explained with one clean example
date: 2026-12-20
type: concept
tags: AL, API, HttpClient, Integration, JSON, Business Central
summary: My first HttpClient post jumped between Client.Get, Client.Post and Client.Send without saying why, so here is the same topic again with one API, one set of variable names, and every step from reading the API documentation to reading the JSON that comes back.
---

I wrote about calling APIs from AL in October.

When I read that post again last week, I got confused by my own examples. One example used `Client.Get`. The next one used `Client.Post`. The third one suddenly used `Client.Send` with a `HttpRequestMessage`. I never explained why I switched.

I also skipped the question every beginner really has: **how do I know what to write?** Which headers? Is the answer a `JsonObject` or a `JsonArray`? Where does `JsonToken` come in?

So I'm writing it again. This time:

- **One API** for every example.
- **The same variable names** in every example.
- **We start from the API documentation**, and every line of code comes from something written there.

My goal: after reading this, you can write your first API call yourself.

---

## The whole idea in 30 seconds

Calling an API is like sending a parcel by courier.

| In real life | In AL |
|---|---|
| The courier who carries it | `HttpClient` |
| The slip with the address and instructions | `HttpRequestMessage` |
| The box with the goods inside | `HttpContent` |
| The label on the box that says what's inside | Content headers (`Content-Type`) |
| The notes on the slip ("call before delivery") | Request headers (`Accept`, API key) |
| The parcel that comes back | `HttpResponseMessage` |

Keep this picture in mind. Every piece of code below is just filling the slip, packing the box, handing it to the courier, and opening what comes back.

---

## What was confusing in my old post

Let me be honest about it first, because I think many beginners get stuck in the same place.

1. **I mixed three styles without saying why.** `Get`, `Post` and `Send` all appeared, and a reader could think they are three different technologies. They are not.
2. **I used `Send` for PATCH but never said the reason.** On older versions there was no `Client.Patch` shortcut, so `Send` was the only way. I didn't write that down.
3. **Headers moved around.** In one place the header went on the request, in another on the content. The examples didn't follow one pattern.
4. **I didn't show how to read the answer.** I printed the response text and stopped there.

The rest of this post fixes these four things.

---

## Lesson 1: Before any code, read the API documentation

This is the step nobody told me about. You don't guess the code. **The API documentation tells you everything**, and you just translate it into AL.

Every API documentation page, good or bad, answers five questions. For our test API, JSONPlaceholder, the "create a post" page looks like this (I made it short):

```text
Create a post

Method:   POST
URL:      https://jsonplaceholder.typicode.com/posts

Headers:
  Content-Type: application/json
  X-Api-Key: <your key>            (our pretend key, see Example 4)

Request body (sample):
  {
    "title": "Hello",
    "body": "My first POST",
    "userId": 1
  }

Response (sample), status 201:
  {
    "title": "Hello",
    "body": "My first POST",
    "userId": 1,
    "id": 101
  }
```

So before writing a single line, I write down these five things:

1. **Method:** POST
2. **URL:** `.../posts`
3. **Headers:** `Content-Type` and the key
4. **What I send:** an object with `title`, `body`, `userId`
5. **What comes back:** an object with the same fields plus `id`

Number 5 is the one that answers "object or array?". We'll come back to it in Lesson 4.

In simple words: the documentation is the recipe. The code is just you cooking it.

---

## Lesson 2: Headers and content, line by line

This is the part that confused me the most when I started. So let's make it boring and mechanical.

Here is what the server receives for the request above. Next to each line, I put the AL line that creates it:

| What the server receives | The AL line that makes it |
|---|---|
| `POST https://.../posts` | `Request.Method('POST');` and `Request.SetRequestUri(PostsUrlTok);` |
| `Accept: application/json` | `RequestHeaders.Add('Accept', 'application/json');` |
| `X-Api-Key: ********` | `RequestHeaders.Add('X-Api-Key', ApiKey);` |
| `Content-Type: application/json` | `ContentHeaders.Add('Content-Type', 'application/json');` |
| `{"title":"Hello", ...}` | `Content.WriteFrom(BodyText);` |

That's it. Every line of the request has exactly one line of AL behind it.

Now, how do you know if a header goes to `RequestHeaders` or `ContentHeaders`? Ask one question:

> **Does this header describe the body?**
> Yes → it goes on the box (`ContentHeaders`).
> No → it goes on the slip (`RequestHeaders`).

- `Content-Type` says "the body is JSON". It describes the body, so it goes on the box.
- `Accept` says "please answer in JSON". It's about the request, so it goes on the slip.
- `X-Api-Key` or `Authorization` says "here is who I am". Also the slip.

And this is how you get each one:

```al
Request.GetHeaders(RequestHeaders);   // the notes on the slip
Content.GetHeaders(ContentHeaders);   // the label on the box
```

Two small things that will save you time:

- If you put `Content-Type` on the request headers, AL stops with a **"Misused header name"** error. That's AL telling you: this label belongs on the box.
- A new `HttpContent` already has `Content-Type: text/plain; charset=utf-8` on it. That's why you'll always see me **remove it first**, then add `application/json`. If you forget, the server reads your JSON as plain text and often answers **415 Unsupported Media Type**.

---

## Lesson 3: Get, Post and Send are not three different things

This is the main point of the post.

`Client.Get`, `Client.Post`, `Client.Put`, `Client.Patch` and `Client.Delete` are **shortcuts**. You give the address (and the box, if there is one), and AL fills the slip for you.

`Client.Send` is the **full form**. You fill the slip yourself in a `HttpRequestMessage`: the method, the address, the request headers and the box. Then you hand it over.

Both reach the server with the same parcel. The only question is: **do you need to write notes on the slip yourself?**

| Your situation | Use |
|---|---|
| A simple call, no special request headers | Shortcut (`Get`, `Post`, `Put`, `Patch`, `Delete`) |
| This call needs its own request headers (API key, `Accept`) | `Send` with `HttpRequestMessage` |
| The method is decided at runtime (a setup field says POST or PATCH) | `Send` with `HttpRequestMessage` |

Look at the documentation again. If it lists a key or any header other than `Content-Type`, you'll need `Send`. `Content-Type` alone doesn't count, because it lives on the box, and the shortcuts take the box.

Now let's see it in code.

---

## The example we'll use everywhere

Every example calls JSONPlaceholder, a free test API that returns fake data. Nothing is really saved there, so you can play safely.

- `https://jsonplaceholder.typicode.com/posts` is the list of all posts. We GET it to read the list, and POST to it to create one.
- `https://jsonplaceholder.typicode.com/posts/1` is post number 1. We GET it to read one post.

All the code lives in one codeunit. Here is the top part with the labels. Every procedure below uses these same names.

```al
codeunit 50160 "ABC Http Demo"
{
    var
        PostsUrlTok: Label 'https://jsonplaceholder.typicode.com/posts', Locked = true;
        PostOneUrlTok: Label 'https://jsonplaceholder.typicode.com/posts/1', Locked = true;
        ApiKeyStorageTok: Label 'ABC_DEMO_API_KEY', Locked = true;
        NoAnswerErr: Label 'The call did not reach the server. Check the URL, your internet connection and the Allow HttpClient Requests setting of the extension.';
        StatusErr: Label 'The server answered with status %1: %2', Comment = '%1 = HTTP status code, %2 = reason phrase';
        NoApiKeyErr: Label 'No API key is saved yet. Save it in Isolated Storage first.';
        NotJsonErr: Label 'The answer from the server is not the JSON we expected.';
        ResultMsg: Label 'Status %1: %2', Comment = '%1 = HTTP status code, %2 = response body';
        OnePostMsg: Label 'User %1 wrote: %2', Comment = '%1 = user id, %2 = post title';
        AllPostsMsg: Label '%1 posts came back. User 1 wrote %2 of them.', Comment = '%1 = number of posts, %2 = posts by user 1';

    // the procedures below go here
}
```

`ABC` is a placeholder prefix. Use your own.

---

## Example 1: GET with the shortcut

We just want to read post number 1. No body, no special headers. The shortcut is perfect:

```al
    procedure GetPostShortcut()
    var
        Client: HttpClient;
        Response: HttpResponseMessage;
        ResponseText: Text;
    begin
        if not Client.Get(PostOneUrlTok, Response) then
            Error(NoAnswerErr);

        if not Response.IsSuccessStatusCode() then
            Error(StatusErr, Response.HttpStatusCode(), Response.ReasonPhrase());

        Response.Content().ReadAs(ResponseText);
        Message(ResultMsg, Response.HttpStatusCode(), ResponseText);
    end;
```

Three steps: send, check, read.

Notice the **two checks**. I see people skip one of them all the time.

- `Client.Get` returns `false` only when there was **no answer at all**: wrong address, no internet, or the extension isn't allowed to make calls.
- `IsSuccessStatusCode()` tells you whether the answer was **good**. A 404 or 500 is still an answer, so `Client.Get` returns `true` for it.

So `true` from `Client.Get` means "the courier came back", not "the delivery went well".

---

## Example 2: The same GET with Send

Now the exact same call, but I fill the slip myself. I also add an `Accept` header, which is a reason to use the full form:

```al
    procedure GetPostWithSend()
    var
        Client: HttpClient;
        Request: HttpRequestMessage;
        RequestHeaders: HttpHeaders;
        Response: HttpResponseMessage;
        ResponseText: Text;
    begin
        // 1. Fill the slip: method, address, request headers
        Request.Method('GET');
        Request.SetRequestUri(PostOneUrlTok);
        Request.GetHeaders(RequestHeaders);
        RequestHeaders.Add('Accept', 'application/json');

        // 2. Hand it to the courier
        if not Client.Send(Request, Response) then
            Error(NoAnswerErr);

        // 3. Check and read, exactly like before
        if not Response.IsSuccessStatusCode() then
            Error(StatusErr, Response.HttpStatusCode(), Response.ReasonPhrase());

        Response.Content().ReadAs(ResponseText);
        Message(ResultMsg, Response.HttpStatusCode(), ResponseText);
    end;
```

Put Example 1 and Example 2 next to each other. Only step 1 is new. The checking and reading part didn't change at all.

That one line, `Client.Get(PostOneUrlTok, Response)`, was doing step 1 for us.

---

## Example 3: POST with the shortcut

Now we send data, so we need a box. Look at the sample body in the documentation from Lesson 1. We build exactly that, field by field:

```al
    procedure CreatePostShortcut()
    var
        Client: HttpClient;
        Content: HttpContent;
        ContentHeaders: HttpHeaders;
        Response: HttpResponseMessage;
        Body: JsonObject;
        BodyText: Text;
        ResponseText: Text;
    begin
        // 1. Pack the box: the body (copied from the sample) and its label
        Body.Add('title', 'Hello from Business Central');
        Body.Add('body', 'My first POST from AL');
        Body.Add('userId', 1);
        Body.WriteTo(BodyText);

        Content.WriteFrom(BodyText);
        Content.GetHeaders(ContentHeaders);
        if ContentHeaders.Contains('Content-Type') then
            ContentHeaders.Remove('Content-Type');
        ContentHeaders.Add('Content-Type', 'application/json');

        // 2. Hand the box to the courier
        if not Client.Post(PostsUrlTok, Content, Response) then
            Error(NoAnswerErr);

        // 3. Check and read
        if not Response.IsSuccessStatusCode() then
            Error(StatusErr, Response.HttpStatusCode(), Response.ReasonPhrase());

        Response.Content().ReadAs(ResponseText);
        Message(ResultMsg, Response.HttpStatusCode(), ResponseText);
    end;
```

How did I know to write `Body.Add('userId', 1)` with a number and not `'1'` in quotes? Because the sample shows `"userId": 1` with no quotes. **Quotes in the sample mean text. No quotes mean a number.** Copy what the sample shows.

The server answers **201 Created** and sends back your post with a new `id`.

---

## Example 4: The same POST with Send, and an API key

Real APIs want a key. The key is a request header, so it belongs on the slip. That's the moment the shortcut is not enough and `Send` comes in.

The box is packed exactly like in Example 3. I didn't change a single line there.

```al
    procedure CreatePostWithSend()
    var
        Client: HttpClient;
        Request: HttpRequestMessage;
        RequestHeaders: HttpHeaders;
        Content: HttpContent;
        ContentHeaders: HttpHeaders;
        Response: HttpResponseMessage;
        Body: JsonObject;
        BodyText: Text;
        ResponseText: Text;
        ApiKey: SecretText;
    begin
        // 1. Pack the box: the body and its label (same as Example 3)
        Body.Add('title', 'Hello from Business Central');
        Body.Add('body', 'My first POST from AL');
        Body.Add('userId', 1);
        Body.WriteTo(BodyText);

        Content.WriteFrom(BodyText);
        Content.GetHeaders(ContentHeaders);
        if ContentHeaders.Contains('Content-Type') then
            ContentHeaders.Remove('Content-Type');
        ContentHeaders.Add('Content-Type', 'application/json');

        // 2. Fill the slip: method, address, request headers
        Request.Method('POST');
        Request.SetRequestUri(PostsUrlTok);
        Request.GetHeaders(RequestHeaders);
        RequestHeaders.Add('Accept', 'application/json');

        if not IsolatedStorage.Get(ApiKeyStorageTok, DataScope::Module, ApiKey) then
            Error(NoApiKeyErr);
        RequestHeaders.Add('X-Api-Key', ApiKey);

        // 3. Put the box with the slip
        Request.Content(Content);

        // 4. Hand it to the courier
        if not Client.Send(Request, Response) then
            Error(NoAnswerErr);

        // 5. Check and read
        if not Response.IsSuccessStatusCode() then
            Error(StatusErr, Response.HttpStatusCode(), Response.ReasonPhrase());

        Response.Content().ReadAs(ResponseText);
        Message(ResultMsg, Response.HttpStatusCode(), ResponseText);
    end;
```

Go back to the table in Lesson 2. Every row of it is now a line in this procedure.

A few things to notice:

- **The key is a `SecretText`.** It comes from Isolated Storage and goes straight into the header. It never sits in a normal `Text` variable, so it doesn't show up in the debugger. I explained how to save the key in my [Isolated Storage post](#/post/2026-10-19-isolated-storage-secrets-masked).
- **I pack the box first, then put it with the slip.** I always finish the body and the `Content-Type` before `Request.Content(Content)`. It's a small habit, but I never have to wonder whether my header reached the request.
- **JSONPlaceholder ignores the key.** It's a test API. With a real API, this is exactly where the key goes. Some APIs want `Authorization: Bearer ...` instead of `X-Api-Key`. The documentation tells you which.

---

## Lesson 4: Reading the answer. Object, array or token?

Until now we just showed the response as text. In real work you want values out of it: a title, an id, an amount.

The big question is: **do I use `JsonObject` or `JsonArray`?**

If JSON in AL is new for you, read my [JsonObject, JsonArray, JsonToken, JsonValue post](#/post/2026-10-25-json-in-al-object-array-token-value) first. It explains each of these types with small examples. Here I only show what you need to read an API answer.

You don't guess this either. **Look at the sample response in the documentation, and look at the first character.**

| The sample starts with | It is | In AL you use |
|---|---|---|
| `{` | one record (an object) | `JsonObject` |
| `[` | a list of records (an array) | `JsonArray` |

For our API:

- `GET /posts/1` returns `{ "userId": 1, "id": 1, "title": "...", "body": "..." }`. It starts with `{`, so it's a `JsonObject`.
- `GET /posts` returns `[ { ... }, { ... }, ... ]`. It starts with `[`, so it's a `JsonArray` of objects.

So where does `JsonToken` come in?

Think of a `JsonToken` as a **closed envelope**. When you ask an object for a field, AL hands you an envelope. AL doesn't know what's inside yet. You open it and say what you expect:

| Inside the envelope (in the sample) | How you open it |
|---|---|
| Text in quotes, like `"Hello"` | `FieldToken.AsValue().AsText()` |
| A number, like `1` | `FieldToken.AsValue().AsInteger()` or `AsDecimal()` |
| `true` or `false` | `FieldToken.AsValue().AsBoolean()` |
| Another `{ ... }` | `FieldToken.AsObject()` |
| Another `[ ... ]` | `FieldToken.AsArray()` |

Again, the sample tells you which one. You just read it.

---

## Example 5: Read one post (the answer is an object)

The sample for `GET /posts/1` starts with `{`, so I read it into a `JsonObject`. Then I take out `title` (text) and `userId` (a number):

```al
    procedure ReadOnePost()
    var
        Client: HttpClient;
        Response: HttpResponseMessage;
        ResponseText: Text;
        PostJson: JsonObject;
        FieldToken: JsonToken;
        PostTitle: Text;
        PostUserId: Integer;
    begin
        // 1. Send and check (same as Example 1)
        if not Client.Get(PostOneUrlTok, Response) then
            Error(NoAnswerErr);

        if not Response.IsSuccessStatusCode() then
            Error(StatusErr, Response.HttpStatusCode(), Response.ReasonPhrase());

        Response.Content().ReadAs(ResponseText);

        // 2. The sample starts with {  so it is one JsonObject
        if not PostJson.ReadFrom(ResponseText) then
            Error(NotJsonErr);

        // 3. "title" is text in quotes
        PostJson.Get('title', FieldToken);
        PostTitle := FieldToken.AsValue().AsText();

        // 4. "userId" is a number without quotes
        PostJson.Get('userId', FieldToken);
        PostUserId := FieldToken.AsValue().AsInteger();

        Message(OnePostMsg, PostUserId, PostTitle);
    end;
```

Read steps 2 to 4 out loud: "It's an object. Get the title envelope, it holds text. Get the userId envelope, it holds a number." That's the whole thinking.

---

## Example 6: Read all posts (the answer is an array)

The sample for `GET /posts` starts with `[`, so I read it into a `JsonArray`. Each item in the list is a `{ ... }`, so each item is an object. Here I count how many posts user 1 wrote:

```al
    procedure ReadAllPosts()
    var
        Client: HttpClient;
        Response: HttpResponseMessage;
        ResponseText: Text;
        PostsArray: JsonArray;
        PostToken: JsonToken;
        PostJson: JsonObject;
        FieldToken: JsonToken;
        Index: Integer;
        UserOneCount: Integer;
    begin
        // 1. Send and check (same as Example 1, different URL)
        if not Client.Get(PostsUrlTok, Response) then
            Error(NoAnswerErr);

        if not Response.IsSuccessStatusCode() then
            Error(StatusErr, Response.HttpStatusCode(), Response.ReasonPhrase());

        Response.Content().ReadAs(ResponseText);

        // 2. The sample starts with [  so it is a JsonArray
        if not PostsArray.ReadFrom(ResponseText) then
            Error(NotJsonErr);

        // 3. Walk through the list. The first item is number 0, not 1.
        for Index := 0 to PostsArray.Count() - 1 do begin
            PostsArray.Get(Index, PostToken);

            // 4. Each item is { ... }  so open the envelope as an object
            PostJson := PostToken.AsObject();

            // 5. Same as Example 5 from here
            PostJson.Get('userId', FieldToken);
            if FieldToken.AsValue().AsInteger() = 1 then
                UserOneCount += 1;
        end;

        Message(AllPostsMsg, PostsArray.Count(), UserOneCount);
    end;
```

You'll see "100 posts came back. User 1 wrote 10 of them."

Notice how step 5 is exactly Example 5. **An array is just a list of the same objects.** Once you can read one, you can read all of them.

If you're on a newer version (runtime 15, BC 2025 release wave 1 or later), there are one-line helpers like `PostJson.GetText('title')` and `PostJson.GetInteger('userId')`. I used the classic `Get` and `JsonToken` way here, because it works on BC 2024 release wave 2 and it shows what really happens. My [JSON in AL post](#/post/2026-10-25-json-in-al-object-array-token-value) goes deeper into objects, arrays and tokens.

---

## What about PUT, PATCH and DELETE?

Once you understand GET and POST, the rest is the same pattern.

With the shortcut, using the same `Client`, `Content` and `Response` names:

```al
Client.Put(PostOneUrlTok, Content, Response);     // replace the whole record
Client.Patch(PostOneUrlTok, Content, Response);   // change only some fields
Client.Delete(PostOneUrlTok, Response);           // remove it, no box needed
```

With `Send`, you only change the method on the slip:

```al
Request.Method('PATCH');
Request.SetRequestUri(PostOneUrlTok);
```

About PATCH: `Client.Patch` arrived with runtime 14, which is Business Central 2024 release wave 2. On older versions there was no PATCH shortcut, so `Send` was the only way. That's why my old post used `Send` for PATCH.

---

## Your turn: write your own call in 6 steps

This is the checklist I use now for any new API.

1. **Read the documentation.** Write down the method, the URL, the headers, a sample body and a sample response.
2. **Pick shortcut or Send.** Any header other than `Content-Type`? Use `Send`. Otherwise a shortcut is fine.
3. **Pack the box** (skip for GET and DELETE). Build a `JsonObject` that looks exactly like the sample body. Quotes mean text, no quotes mean a number. Then `WriteFrom`, remove the old `Content-Type`, add `application/json`.
4. **Fill the slip** (only with `Send`). `Method`, `SetRequestUri`, then every non-`Content-Type` header on `RequestHeaders`.
5. **Send and check twice.** Did an answer come back? Was it a good answer?
6. **Read the answer.** Look at the first character of the sample response. `{` means `JsonObject`, `[` means `JsonArray`. Get each field as a `JsonToken` and open it the way the sample shows.

The easiest way to start: copy Example 4, change the URL, the headers and the body fields to match your documentation, and then add the reading part from Example 5 or 6.

---

## Errors I see most

| What you see | What it usually means |
|---|---|
| "Misused header name" | `Content-Type` went on request headers. Move it to `ContentHeaders`. |
| 415 Unsupported Media Type | The default `text/plain` stayed on the box. Remove it, then add `application/json`. |
| 401 or 403 | The key is missing, wrong, or sent with the wrong header name. |
| 400 Bad Request | The body doesn't match the sample. Check field names, and text vs number. |
| `Get`/`Post`/`Send` returns `false` | No answer at all. Check the URL and the **Allow HttpClient Requests** setting on the extension. |
| `ReadFrom` fails | You used `JsonObject` but the answer starts with `[`, or the other way round. |
| An error on `AsInteger()` or `AsText()` | The value isn't what you thought. Check the sample for quotes again. |

And one more: if the call returned `false`, don't read `Response.Content()`. There is nothing to read, and AL throws an error.

---

## See it yourself

1. Copy the codeunit into a sandbox extension.
2. Add a permission set, as every extension should have one:

```al
permissionset 50160 "ABC Http Demo"
{
    Assignable = true;
    Caption = 'ABC Http Demo';
    Permissions = codeunit "ABC Http Demo" = X;
}
```

3. Publish, then open **Extension Management**, pick your extension, choose **Configure**, and turn on **Allow HttpClient Requests**. Sandboxes block outgoing calls until you do this.
4. Call `GetPostShortcut` and `GetPostWithSend` from a page action. You'll get the same answer from both.
5. Call `ReadOnePost` and `ReadAllPosts` to see real values instead of raw text.
6. Save any test value as the key in Isolated Storage before you try `CreatePostWithSend`.

---

## What I want you to remember

- **The documentation is the recipe.** Method, URL, headers, sample body, sample response. Every line of code comes from one of these.
- **Shortcuts (`Get`, `Post`, `Put`, `Patch`, `Delete`) fill the slip for you.** `Send` lets you fill it yourself. Use `Send` when the call needs its own request headers.
- **Does the header describe the body?** Box (`ContentHeaders`). Otherwise, slip (`RequestHeaders`).
- **Always check twice:** did an answer come back, and was it a good answer.
- **`{` means `JsonObject`, `[` means `JsonArray`.** A `JsonToken` is a closed envelope, and the sample tells you how to open it.

When I finally saw `Get` and `Send` side by side, and learned to read the sample response before writing code, the whole thing became simple. I hope this version does the same for you.

---

### Sources

- [Call external services with the HttpClient data type](https://learn.microsoft.com/dynamics365/business-central/dev-itpro/developer/devenv-httpclient)
- [HttpClient data type](https://learn.microsoft.com/dynamics365/business-central/dev-itpro/developer/methods-auto/httpclient/httpclient-data-type)
- [HttpClient.Send method](https://learn.microsoft.com/dynamics365/business-central/dev-itpro/developer/methods-auto/httpclient/httpclient-send-method)
- [HttpClient.Patch method](https://learn.microsoft.com/dynamics365/business-central/dev-itpro/developer/methods-auto/httpclient/httpclient-patch-method)
- [HttpHeaders.Add(Text, SecretText) method](https://learn.microsoft.com/dynamics365/business-central/dev-itpro/developer/methods-auto/httpheaders/httpheaders-add-string-secrettext-method)
- [IsolatedStorage.Get(Text, DataScope, var SecretText) method](https://learn.microsoft.com/dynamics365/business-central/dev-itpro/developer/methods-auto/isolatedstorage/isolatedstorage-get-string-datascope-secrettext-method)
- [JsonObject.Get(Text, var JsonToken) method](https://learn.microsoft.com/dynamics365/business-central/dev-itpro/developer/methods-auto/jsonobject/jsonobject-get-method)
- [JsonObject.GetText method](https://learn.microsoft.com/dynamics365/business-central/dev-itpro/developer/methods-auto/jsonobject/jsonobject-gettext-method)
