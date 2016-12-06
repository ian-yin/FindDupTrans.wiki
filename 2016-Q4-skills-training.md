# REST API

## What's REST?

REST is one of a number of different ways of making other applications to read and update information on your site via the Web. In contrast to other techniques such as SOAP or XML-RPC, REST encourages developers to rely on HTTP methods (such as GET and POST) to operate on resources.

http://web.archive.org/web/20130116005443/http://tomayko.com/writings/rest-to-my-wife

## Planning and Creating Endpoints

### 0. Resources: Users

### 1. An API action plan might look like this:

Users

  - Create
  - Read
  - Update
  - Delete
  - List
  - Followers

### 2. Turning this action plan into actual endpoints

#### Get resources 

  - GET /users - Some paginated list of users
  - GET /users/X - Just user X
  - GET /users/X,Y,Z - Multiple users
  - GET /users/X/followers - Find all the followers for a specific user.
  - GET /users/X/followers/Y - Find a specific follower for a specific user.

> In these examples X and Y can be an auto-incrementing ID as many developers will assume. One important factor to take into consideration with auto-incrementing ID’s is that anyone with access to your API will know exactly how many resources you have, which might not be a statistic you want them to have.
> 
> For example, consumers could write a script which hits /users/1, then /users/2 and /users/3, etc., scraping all data as it goes.
> 
> Instead, looking at using a universal unique identifier (UUID) is often a good idea.

#### Delete resources

  - DELETE /users/X - Delete a single user.
  - DELETE /users/X,Y,Z - Delete a bunch of users.
  - DELETE /users - This is a potentially dangerous endpoint that could be skipped, as it should delete all users.

#### POST vs PUT

Generally, PUT is used if you know the entire URL beforehand and the action can be done over and over again without causing different results.

If you have multiple images for users, maybe you could use the following:

  - POST /users/X/images

Then multiple attempts would be different images. If you know you are only going to have one image and a new attempt is an override, then the following would be ideal:

  - PUT /users/X/image

> Do not try and tie an HTTP Method to one CRUD
action only.

#### Verb or Noun in Request URLs?

  - Verb - a word used to describe an action, state, or occurrence.
  - Noun - a word that functions as the name of some specific thing or set of things.

***In the following examples 1 and 2, the request URLs are using verbs.***

Example 1 (bad)

```
POST /SendUserMessage HTTP/1.1
Host: example.com
Content-Type: application/x-www-form-urlencoded

username=philsturgeon&message=Hello!
```

Example 2 (bad)

```
POST /users/philsturgeon/send-message HTTP/1.1
Host: example.com
Content-Type: application/json

{ "message" : "Hello!" }
```

***But the API only needs one verb - the HTTP Method (POST, GET, PATCH, DELETE, etc). All other verbs need to stay out of the URL.***

Example 3 (more RESTful)

```
POST /users/philsturgeon/messages HTTP/1.1
Host: example.com
Content-Type: application/json

{ "message" : "Hello!" }
```

We are creating a new message that belongs to a user. Other HTTP actions can be made to the identical URL:
  
  - GET /users/philsturgeon/messages - Get all messages for philsturgeon
  - DELETE /users/philsturgeon/messages - Delete all messages for philsturgeon

### 3. Endpoints

Below is the example of how to turn an action into endpoint.

| Action         | Endpoint               |
|----------------|------------------------|
| Create         | POST /users            |
| Read           | GET /users/X           |
| Update         | PUT /users/X           |
| Delete         | DELETE /users/X        |
| List           | GET /users             |
| Followers      | GET /users/X/followers |
| Send messages  | POST /users/X/messages |

## Input and Output

> It’s really just HTTP "requests" and "responses"

### Request

```
POST /inventory/books/_search HTTP/1.1
Host: e112a9580d79dc683f39a4215f209b53.ap-southeast-2.aws.found.io:9243
Content-Type: application/json
Authorization: Basic ZWxhc3RpYzp4eXE4Wlg1TzJKT0RLYVFVcklBakVNS24=
Cache-Control: no-cache
Postman-Token: 48a280c0-d1cb-b817-e3c2-a82733513600

{
	"query": {
		"match": { "name": "API" }
	}
}
```

### Response

```
Access-Control-Allow-Credentials: true
Access-Control-Allow-Headers: Origin, Accept, Content-Type, Authorization, X-Requested-With
Access-Control-Allow-Methods: DELETE, GET, HEAD, OPTIONS, POST, PUT
Access-Control-Allow-Origin: chrome-extension://fhbjgbiflinjbdggehcddcbncdddomop
Access-Control-Max-Age: 1728000
Connection: keep-alive
Content-Encoding: gzip
Content-Length: 293
Content-Type: application/json; charset=UTF-8
Date: Thu, 01 Dec 2016 11:17:09 GMT
Server: fp/0d3c07
X-Found-Handling-Cluster: e112a9580d79dc683f39a4215f209b53
X-Found-Handling-Instance: instance-0000000001
X-Found-Handling-Server: 10.0.27.187

{
  "took": 17,
  "timed_out": false,
  "_shards": {
    "total": 5,
    "successful": 5,
    "failed": 0
  },
  "hits": {
    "total": 1,
    "max_score": 0.25811607,
    "hits": [
      {
        "_index": "inventory",
        "_type": "books",
        "_id": "AViWQtf6Nse952RHnFOe",
        "_score": 0.25811607,
        "_source": {
          "name": "Build APIs that you never hate Edition 2",
          "isbn": "0123456789",
          "price": 23.2,
          "description": "How to plan and create REST APIs"
        }
      }
    ]
  }
}
```

### Content structure

Whichever framework with knowledge of REST you use, you would find that the data is not in their specific preferred format.

#### 1. JSON-API

There is one recommended format on [JSON-API](http://jsonapi.org/format/), which maybe you all just want to use. It suggests that both single resources and resource collections should both be inside a plural key.

```
{
  "posts": [{
    "id": "1",
    "title": "Rails is Omakase"
  }]
}
```

Pros

  - Consistent response. It always has the same structure 

Cons

  - Some RESTful/Data utilities freak about having single responses in an array
  - Potentially confusing to humans

#### 2. Twitter-style

Ask for one user get one user:

```
{
  "name": "Hulk Hogan",
  "id": "100002"
}
```

Ask for a collection of things, and get a collection of things:

```
[ 
  {
    "name": "Hulk Hogan",
    "id": "100002"
  },
  {
    "name": "Mick Foley",
    "id": "100003"
  }
]
```

Pros

  - Minimalistic response
  - Almost every framework/utility can comprehend it

Cons

  - No space for pagination or other metadata

This is potentially a reasonable solution if you will never use pagination or metadata.

#### 3. Facebook-style

Ask for one user get one user:

```
{
  "name": "Hulk Hogan",
  "id": "100002"
}
```

Ask for a collection of things, and get a collection of things, but names- paced:

```
{
  "data": [
    {
      "name": "Hulk Hogan",
      "id": "100002"
    },
    {
      "name": "Mick Foley",
      "id": "100003"
    }
  ]
}
```

Pros

  - Space for pagination and other metadata in collection
  - Simplistic response even with the extra namespace

Cons

  - Single items still can only have metadata by embedding it in the item resource

#### 4. Much Namespace, Nice Output

Namespace the single items.

```
{
  "data": {
    "name": "Phil Sturgeon",
    "id": "511501255"
  }
}
```

Namespace the multiple items.

```
{
  "data": [ 
    {
      "name": "Hulk Hogan",
      "id": "100002"
    },
    {
      "name": "Mick Foley",
      "id": "100003"
    }
  ]
}
```

> This is close to the JSON-API response, has the benefits of the Facebook approach, and is just like Twitter, but everything is namespaced.

```
{
  "data": {
    "name": "Hulk Hogan",
    "id": "100002"
    "comments": {
      "data": [
        {
          "id": 123423
          "text": "Sorry I said those inappropriate things!"
        }
      ]
    }
  }
}
```

So here we can see the benefits of keeping the root scope generic. We know that a user is being returned, because we are requesting a user, and when comments are being returned we wrap that in a "data" item so that pagination, or links, can be added to that nested data too.

## Status Codes, Errors and Messages

If a valid request comes in for data, you show data. If creating something on the API with valid data, you show the created object. If something goes wrong, however, you want to let people know what is wrong using two simultaneous approaches:

1. HTTP status codes
2. Custom error codes and messages

### Error Codes and Error Messages

Twitter does a great job of having HTTP status codes documented and having specific error codes for other issues. [https://dev.twitter.com/overview/api/response-codes](https://dev.twitter.com/overview/api/response-codes)

### Error Responses

From [JSON-API](http://jsonapi.org/format/#errors), an error object MAY have the following members:

  - "id" - A unique identifier for this particular occurrence of the problem.
  - "href" - A URI that MAY yield further details about this particular occurrence of the problem.
  - "status" - The HTTP status code applicable to this problem, expressed as a string value.
  - "code" - An application-specific error code, expressed as a string value.
  - "title" - A short, human-readable summary of the problem. It SHOULD NOT change from occurrence to occurrence of the problem, except for purposes of localization.
  - "detail" - A human-readable explanation specific to this occurrence of the problem.
  - "links" - Associated resources, which can be dereferenced from the request document.
  - "path" - The relative path to the relevant attribute within the associated resource(s). Only appropriate for problems that apply to a single resource or type of resource.

When constructing your API error responses, you pretty much just need to make an array with items that looks a bit like this.

```
{
  "errors": [{
    "code": "ERR-01234",
    "title": "OAuth Exception",
    "details": "Session has expired at unix time 1385243766. The current unix time is 1385848532.",
    "href": "http://example.com/docs/errors/#ERR-01234"
  }]
}  
```

## Endpoint Testing

With an API, there are a few things to test, but the most basic idea is, "when I request this URL, I want to see a foo resource", and "when I throw this JSON at the API, it should a) accept it or b) freak out."

This can be done in several ways, and a lot of people will instantly try to unit test it, but that quickly becomes a nightmare. While you might think just writing a bit of code with your favourite HTTP client is simple, if you have over 50 endpoints and want to do multiple checks per endpoint, you end up with a mess of code which can become hard to maintain, especially if your favourite HTTP client releases a major version with a brand new interface. The more code you have in your tests, the higher the chances of your tests being rubbish.

One very simplistic approach will be to use a BDD (Behaviour Driven Development) tool e.g:Behat and Cubumber.

Time for [an example](https://github.com/philsturgeon/build-apis-you-wont-hate/blob/master/chapter5/app/tests/behat/features/places.feature)

```
Feature: Places

Scenario: Listing all places is not possible 
    When I request "GET /places"
    Then I get a "400" response

Scenario: Finding a specific place
    When I request "GET /places/1"
    Then I get a "200" response
    And scope into the "data" property
    And the properties exist:
        """
        id
        name
        lat
        lon
        address1
        address2
        city
        state
        zip
        website
        phone
        """
    And the "id" property is an integer

Scenario: Searching non-existent places
    When I request "GET /places?q=c800e42c377881f8ae509cf9a516d4eb59&lat=1&lon=1" 
    Then I get a "200" response
    And the "data" property contains 0 items

Scenario: Wrong Arguments for user follow 
    Given I have the payload:
        """
        {"is_following": "foo"}
        """
    When I request "PUT /users/1" 
    Then I get a "400" response
```

## Data Relationships

> Users have comments. Authors have one or many books. Books belong to a publisher.

### 1. Subresources

If an API has places as a resource and wants to allow access to a places check-ins, an endpoint could be made to handle exactly that:

```
/places/X/checkins
```

The downside here is that if you have already requested GET /places/X, then fetching the check-ins will require an extra HTTP request. That also assumes the only related data is check-ins. When the API also has images, and current_campaign to look up, using “subresources” would only mean that two extra HTTP requests per place need to happen.

Some may try to avoid going over HTTP too many times by shoving as much data as possible into one request, so when you call the /places endpoint you automatically get checkins, current_campaign and images. Unfortunately, shoving all of the information into the response (whether or not the client has indicated any interest in it) means waiting for huge file downloads full of irrelevant data.

The trade-off here is between downloading enough data to avoid making the user wait for subsequent loads and downloading too much data to make them wait for the initial load is hard. An API needs the flexibility, and making subresources the only way to load related data is restrictive for the API consumer.

### 2. Foreign Key Arrays

Another approach to related data is to provide an array of foreign keys in the output.

```
{
  "post": {
    "id": 1
    "title": "Progressive Enhancement is Dead",
    "_links": {
      "comments": ["1", "2"]
    }
  }
}
```

Here you still end up with one extra requests, but at least you can take those IDs and make a grouped request like ```/comments/1,2```.

### 3. Compound Documents (aka Sideloading)

Instead of just putting the foreign keys into the resource, you can take things a step further and sideload the data.

```
{
  "posts": [{
    "id": "1"
    "title": "Awesome API Book",
    "_links": {
      "comments": ["1", "2"] 
    },{
    "id": "2"
    "title": "But Really That API Book",
    "_links": {
      "comments": ["3"]
    }
  }],
  "_linked": {
    "comments": [
      {
        "id": "1"
        "message": "Great book",
        "created_at": "2014-08-23T18:20:03Z"
      }, 
      {
        "id": "2"
        "message": "I lolled",
        "created_at": "2014-08-24T20:04:01Z"
      }, 
      {
        "id": "3"
        "message": "Ugh JSON-API...",
        "created_at": "2014-08-29T14:01:13Z"
      } 
    ]
  } 
}
```

### 4. Embedded Documents (aka Nesting)

An API consumer could call the endpoint with the following query string parameter: ```/places?include=checkins,images```

This would include the checkins for that place, and the images inside the place resource:

```
{
  "data": [
    {
      "id": 2,
	   "name": "Videology",
      "lat": 40.713857,
      "lon": -73.961936,
      "created_at": "2013-04-02",
      "checkins" : [
        // ...
      ],
      "merchant" : {
        // ...
      }
    },
    {
      "id": 1,
      "name": "Barcade",
      "lat": 40.712017,
      "lon": -73.950995,
      "created_at": "2012-09-23",
      "checkins" : [
        // ...
      ],
      "merchant" : {
        // ...
      }
    }
  ]
}
```

It can reduce HTTP requests or reduce download size depending on what the consumer wants.

### 5. Summary

The most important thing here is that an API has some way to include related data. Regardless of whether sideloading or embedding is the approach used, it is important to pick one.

## Debugging

There are a few methods you can utilize for debugging:

  - Command-line debugging
  - Browser debugging
  - Network debugging

### Command-line debugging

```
$ curl -X POST http://localhost/users/fg345d/followers --data @payload.json
```

> It is not the most complicated way to initiate a request, but it is not the easiest. You will need to update that payload.json every time, or have a bunch of JSON in the CLI

### Browser debugging

A well built RESTful API will requires the use of HTTP headers. A "HTTP client" or "REST client" allows to 

  - format HTTP request through a convenient GUI, choosing the HTTP verb, adding headers, entering a body, etc.,
  - present the HTTP response to you with formatting or in source view if you prefer.

### Network debugging

Sometimes you need to debug what is happening to your API when the requests are not completely in control. You need to debug network activity to find out what is actually happening by spying on the request and getting the response.

[Wireshark](https://www.wireshark.org/) is handy for Linux/OSX users, and [Fiddler](http://www.telerik.com/fiddler) is fun for Windows users.

## Authentication

### When is Authentication Useful?

**Read-only APIs** - If your API is entirely read-only and the data is not sensitive.

> There is the concern about attacking API with DDoS attacks.

> Use some form of authentication would limit the vectors of attack. To get a response from the API, they would need to be a valid user, and therefore the user’s account could be throttled or deactivated if malicious activity was detected.

> This does not entirely negate DDoS attacks, but it can help your API do less work as the request will terminate much sooner if an invalid user is found

**Internal APIs** - API runs over a private network or is locked down with firewall rules and you do not require user context for your API, then you could probably skip authentication.

> One concern with just leaving all the security up to the network is that, if the network is breached, then hackers would be able to do rather a lot of damage. However, if hackers are 'all up in your networks', then you probably have a lot of security issues already.

### Different Approaches to Authentication

**Approach #1: Basic Authentication** - HTTP Basic, which is most like the standard username/password approach.

Pros

  - Easy to implement
  - Easy to understand
  - Works in the browser and any other HTTP client

Cons

  - Is ludicrously insecure over HTTP
  - Is fairly insecure over HTTPS
  - Passwords can be stored by the browser,meaning a honeypot of user data is sitting around waiting to be gobbled up.

```
Authorization: Basic QWxhZGRpbjpvcGVuIHNlc2FtZQ==

$php -a
php > echo base64_decode('QWxhZGRpbjpvcGVuIHNlc2FtZQ==');
Aladdin:open sesame
```

**Approach #2: Digest Authentication** - Similar to Basic, but is designed to improve on the security concerns. Unlike the Base64-based passwords used in the basic auth, it will calculate a MD5 hash and send that.

Pros

  - Password is not transmitted in plain text
  - Generally speaking, more secure than basic auth
  - Easier to implement than some approaches

Cons

  - Harder than basic auth to implement well
  - Easy to implement badly
  - Still insecure over HTTP
  - Just like basic auth, passwords can still be stored by the browser

**Approach #3: OAuth 2.0**

  - Users are simply getting an access token
  - Rely on SSL to handle the encryption of the request
  - The access tokens will (can) expire after an arbitrary period of time, which is defined by the OAuth server.

You can usually pass access tokens to the server as an HTTP request header:

```
file_get_contents('https://graph.facebook.com/me?access_token=vr5HmMkzlxKE70W1y4Mi');
```

OR

```
POST /moments/1/gift HTTP/1.1
Host: api.example.com
Authorization: Bearer vr5HmMkzlxKE70W1y4Mi
Content-Type: application/json

{ "user_id" : 2 }
```

>Grant Types
>
>OAuth 2.0 provides the ability to have multiple (even custom) grant types. Grant types are essentially a “mode” in which the OAuth 2.0 server will run, expecting different inputs and maybe providing different outputs.
>
>The most common OAuth 2.0 Grant Type is authorization_code which consists of 2 requests and 2 responses in total. An authorization request + response, and a token request + response.
>
>E.g:
>
>A client web app creates a link to the OAuth Server of the service they would like to log into (e.g. Facebook), and the user logs in. Facebook redirects the user back to the client web app’s ‘Callback URL’ with a ?code=FOO variable in the query string. The web app then takes that code and makes a second request to Facebook (usually a POST, but sometimes a GET depending on which popular API you look at) and Facebook then offers up an access token in the response.

Implementing an OAuth 2.0 Server

  - http://bshaffer.github.io/oauth2-server-php-docs/
  - http://oauth2.thephpleague.com/

**Other Approaches**

  - [OpenID](https://openid.net/)
  - [Hawk](https://github.com/hueniverse/hawk)
  - [Oz](https://github.com/hueniverse/oz)

## HATEOAS 

### Introduction

Hypermedia as the Engine of Application State. It basically means two things for your API:

  1. Content negotiation 
  2. Hypermedia controls

>Example: **Stack Overflow**
>
>There are Users, Questions and Answers. When you want to see a list of your questions, you don't go to a documentation website, get an URI template for listing your questions, fill a placeholder with your user id and paste it on your brownser. ***You simply click on a link to another document described as the list of questions, and you don't even care about what the exact URI is. That's what HATEOAS means in practice.***

### Content Negotiation

A list of resources can be represented in different formats depending on the Accept header.

```
GET /places HTTP/1.1
Host: localhost:8000
Accept: application/json
```

```
GET /places HTTP/1.1
Host: localhost:8000
Accept: application/x-yaml
```

Accept header detection [example](https://github.com/philsturgeon/build-apis-you-wont-hate/blob/1ca0d2cae7dc5cd5bf1a6f9b6352cdbfab2d1317/chapter12/app/controllers/ApiController.php#L81-L122)

>Changing the Accept header and seeing the Content-Type header in the response

This is not the end of the conversation for content negotiation as there is more to talk about with vendor-based MIME types for resources, which can also be versioned.

### Hypermedia Controls

What are hypermedia controls? 
  
  - They are just links to other content, relationships, and further actions. These allow a consumer to browse around the API, discovering actions as it goes.
  - By using that, the client should obtain all URIs for every resource it needs by following links in the representation of resources themselves.

```
{
  "data": [
    "id": 1,
    "name": "Mireille Rodriguez",
    "address1": "12106 Omari Wells Apt. 801",
    "address2": "",
    "city": "East Romanberg",
    ...
    "links": [
      {
        "rel": "self",
        "uri": "/places/2"
      },
      {
        "rel": "place.checkins",
        "uri": "/places/2/checkins"
      },
      {
        "rel": "place.image",
        "uri": "/places/2/image"
      }
    ]
  ]
}
```

## Caching REST API

The best way to cache your API is to put a gateway cache (or reverse proxy) in front of it. Some frameworks provide their own reverse proxies, but a very powerful, open-source one is Varnish.

```
GET /article/1234 HTTP/1.1
   - The resource is not cached yet
   - Send request to the API
   - Store response in cache and return

GET /article/1234 HTTP/1.1
   - The resource is cached
   - Return response from cache

PUT /article/1234 HTTP/1.1
   - Unsafe method, send to API

PURGE /article/1234 HTTP/1.1
   - API sends PURGE method to the cache
   - The resources is removed from the cache

GET /article/1234 HTTP/1.1
   - The resource is not cached yet
   - Send request to the API
   - Store response in cache and return
```

## References

  - https://www.drupal.org/project/restful
  - http://jsonapi.org/format/
  - http://restcookbook.com/