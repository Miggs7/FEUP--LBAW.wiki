# EAP: Architecture Specification and Prototype

## A7: Web Resources Specification

This artifact documents the architecture of the web application to be developed.


### 1. Overview

An overview of the web application to implement is presented in this section, where the modules are identified and briefly described. 

|   |   |
|---|---|
|M01: Authentication and Individual Profile   | Web resources associated with user authentication and profile management. Includes the following system features: login/logout,view and edit personal profile information.   |
|M02: Items   | Web resources associated with library items. Includes the following system features: items list and search, view item description and add item to auction.  |
|M03: Reviews and Wishlists |  Web resources associated with reviews and wishlist. Includes the following system features: add review, remove review; add and remove items from the wishlist.   |
|M04: Auctions              | Web resources associated with auctions. Includes the following system features: create auction, bid auction, remove auction, bid auction, cancel bid,review auction. |
|M05: User and Auction Administration and Static pages| Web resources associated with user management specifically: view and search users, ban user accounts; view and search auctions, cancel auctions.Web resources associated with static content are associated with this module: about, contact, FAQ |


### 2. Permissions

This section defines the permissions used in the modules to establish the conditions of access to resources.

|   |   |   |
|---|---|---|
|**PUB**| Public | Users without privileges   |
|**USR**| User  | Authenticated users  |
|**AUC**| Auctioneer  | Users that put an item for auction  |
|**BID**| Bidder  | Users that bid an item for auction  |
|**MAN**| Manager  |System managers   |

### 3. OpenAPI Specification

OpenAPI specification in YAML format to describe the web application's web resources.

You can find the `a7_openapi.yaml` file [here](https://git.fe.up.pt/lbaw/lbaw2223/lbaw22132/-/blob/main/a7/a7_openapi.yaml)

```yaml
openapi: "3.0.0"

info:
  version: "1.0"
  title: "LBAW Online Auctions Web API"
  description: "Web Resources Specification (A7) for Online Auctions"

servers:
  - url: http://lbaw.fe.up.pt
    description: "production server"

externalDocs:
  description: Find more info here.
  url: https://git.fe.up.pt/lbaw/lbaw2223/lbaw22132/-/wikis/eap#a7-web-resources-specification

tags:
  - name: "M01: Authentication and Individual Profile"
  - name: "M02: Items"
  - name: "M03: Reviews and Watchlist"
  - name: "M04: Auctions"
  - name: "M05: User and Auction Administration and Static pages"

paths:
  /login:
    get:
      operationId: R101
      summary: "R101: Login Form"
      description: "Provide login form. Access: PUB"
      tags:
        - "M01: Authentication and Individual Profile"
      responses:
        "200":
          description: "Ok. Show Log-in UI"
    post:
      operationId: R102
      summary: "R102: Login Action"
      description: "Processes the login form submission. Access: PUB"
      tags:
        - "M01: Authentication and Individual Profile"

      requestBody:
        required: true
        content:
          application/x-www-form-urlencoded:
            schema:
              type: object
              properties:
                email: # <!--- form field name
                  type: string
                password: # <!--- form field name
                  type: string
              required:
                - email
                - password

      responses:
        "302":
          description: "Redirect after processing the login credentials."
          headers:
            Location:
              schema:
                type: string
              examples:
                302Success:
                  description: "Successful authentication. Redirect to home."
                  value: "/"
                302Error:
                  description: "Failed authentication. Redirect to login form."
                  value: "/login"

  /logout:
    post:
      operationId: R103
      summary: "R103: Logout Action"
      description: "Logout the current authenticated user. Access: USR, MAN"
      tags:
        - "M01: Authentication and Individual Profile"
      responses:
        "302":
          description: "Redirect after processing logout."
          headers:
            Location:
              schema:
                type: string
              examples:
                302Success:
                  description: "Successful logout. Redirect to home"
                  value: "/"

  /register:
    get:
      operationId: R104
      summary: "R104: Register Form"
      description: "Provide new user registration form. Access: PUB"
      tags:
        - "M01: Authentication and Individual Profile"
      responses:
        "200":
          description: "Ok. Show Sign-Up UI"

    post:
      operationId: R105
      summary: "R105: Register Action"
      description: "Processes the new user registration form submission. Access: PUB"
      tags:
        - "M01: Authentication and Individual Profile"

      requestBody:
        required: true
        content:
          application/x-www-form-urlencoded:
            schema:
              type: object
              properties:
                name:
                  type: string
                email:
                  type: string
                picture:
                  type: string
                  format: binary
              required:
                - email
                - password

      responses:
        "302":
          description: "Redirect after processing the new user information."
          headers:
            Location:
              schema:
                type: string
              examples:
                302Success:
                  description: "Successful authentication. Redirect to homepage."
                  value: "/"
                302Failure:
                  description: "Failed authentication. Redirect to login form."
                  value: "/login"

  /user/{id}:
    get:
      operationId: R106
      summary: "R106: View user profile"
      description: "Show the individual user profile, will show a form is user is in its own profile. Access: USR"
      tags:
        - "M01: Authentication and Individual Profile"

      parameters:
        - in: path
          name: id
          schema:
            type: integer
          required: true

      responses:
        "200":
          description: "Ok. Show User Profile UI"
    
  /user/{id}/edit:
    put:
      operationId: R107
      summary: "R107: Edit user profile Action"
      description: "Edit the individual user profile. Access: USR"
      tags:
        - "M01: Authentication and Individual Profile"

      requestBody:
        required: true
        content:
          application/x-www-form-urlencoded:
            schema:
              type: object
              properties:
                name:
                  type: string
                email:
                  type: string
                username:
                  type: string
                password:
                  type: string
      responses:
        "200":
          description: "Ok. Edit User Profile UI"

  /item/{id}:
    get:
      operationId: R201
      summary: "R201: View item page"
      description: "Show the item page. Access: USR"
      tags:
        - "M02: Items"

      parameters:
        - in: path
          name: id
          schema:
            type: integer
          required: true

      responses:
        "200":
          description: "Ok. Show Item Page UI"

  /api/item:
    get:
      operationId: R202
      summary: "R202: Search Works API"
      description: "Searches for items and returns the results as JSON. Access: PUB."

      tags:
        - "M02: Items"

      parameters:
        - in: query
          name: query
          description: String to use for full-text search
          schema:
            type: string
          required: false
        - in: query
          name: name
          description: Name of the item
          schema:
            type: string
          required: false
        - in: query
          name: description
          description: Description of the auction
          schema:
            type: string
          required: false

      responses:
        "200":
          description: Success
          content:
            application/json:
              schema:
                type: array
                items:
                  type: object
                  properties:
                    id:
                      type: string
                    name:
                      type: string
                    description:
                      type: string
                example:
                  - id: 1
                    name: Rihanna Vinyl
                    description: Good pop music album.
                  - id: 2
                    name: Mr. Bean Movie DVD
                    description: Very funny movie.

  /watchlist/{id}:
    get:
      operationId: R302
      summary: "R302: View User watchlist Page"
      description: "Show the individual user watchlist page. Access: PUB"
      tags:
        - "M03: Reviews and Watchlist"

      parameters:
        - in: path
          name: id_bidder
          schema:
            type: integer
          required: true
        - in: path
          name: id_auction
          schema:
            type: integer
          required: true

      responses:
        "200":
          description: "Ok. Show User watchlist page UI"

  /watchlist/{id}/add:
    post:
      operationId: R303
      summary: "R303: Add auction to watchlist Action"
      description: "Add auction to watchlist. Access: USR"
      tags:
        - "M03: Reviews and Watchlist"

      requestBody:
        content:
          application/x-www-form-urlencoded:
            schema:
              type: object
              properties:
                id_auction: # <!--- form field name
                  type: integer
                id_bidder:
                  type: integer
              required:
                - id_bidder
                - id_auction

      responses:
        "302":
          description: "Redirect after updating the watchlist."
          headers:
            Location:
              schema:
                type: string
              examples:
                302Success:
                  description: "Successful update!"
                  value: "/watchlist/{id_bidder}"
                302Failure:
                  description: "Failed update."
                  value: "/watchlist/{id_bidder}"

  /watchlist/{id}/delete:
    delete:
      operationId: R304
      summary: "R304: Delete auction from watchlist"
      description: "Delete auction from watchlist. Access: AUC"
      tags:
        - "M03: Reviews and Watchlist"
      
      parameters:
        - in: path
          name: id_bidder
          schema:
            type: integer
          required: true
        - in: path
          name: id_auction
          schema:
            type: integer
          required: true
          
      responses:
        '302':
          description: 'Redirect after auction removal from watchlist.'
          headers:
            Location:
              schema:
                type: string
              examples:
                302Success:
                  description: 'Auction Removed! Redirect to watchlist'
                  value: '/watchlist/{id_bidder}'
                302Failure:
                  description: 'Failed to remove auction. Redirect to watchlist'
                  value: '/watchlist/{id_bidder}'

  /review/new:
    post:
      operationId: R305
      summary: "R305: Add Review Action"
      description: "Add auction to watchlist. Access: USR"
      tags:
        - "M03: Reviews and Watchlist"

      requestBody:
        content:
          application/x-www-form-urlencoded:
            schema:
              type: object
              properties:
                id_auction: # <!--- form field name
                  type: integer
                id_bidder:
                  type: integer #<!-- Author
                id_auctioneer:
                  type: integer #<!-- Author
              required:
                - id_auction

      responses:
        "302":
          description: "Redirect after updating the watchlist."
          headers:
            Location:
              schema:
                type: string
              examples:
                302Success:
                  description: "Successful update!"
                  value: "/auction/{id_auction}"
                302Failure:
                  description: "Failed update."
                  value: "/auction/{id_auction}"

  /auction/{id}:
    get:
      operationId: R401
      summary: "R401: View Auction Page"
      description: "Show the individual auction page. Access: PUB"
      tags:
        - "M04: Auctions"

      parameters:
        - in: path
          name: id_auction
          schema:
            type: integer
          required: true

      responses:
        "200":
          description: "Ok. Show Auction Page UI"
  

  /auction/{id}/bid:
    put:
      operationId: R402
      summary: "R402: Make a Bid"
      description: "Update current auction bid. Access: BID"
      tags:
        - "M04: Auctions"

      parameters:
        - in: path
          name: id_auction
          schema:
            type: integer
          required: true
        - in: path
          name: bid_value
          schema:
            type: number
          required: true

      responses:
        "302":
          description: "Redirect after bidding."
          headers:
            Location:
              schema:
                type: string
              examples:
                302Success:
                  description: "Successful update!"
                  value: "/auction/{id}"
                302Failure:
                  description: "Failed update."
                  value: "/auction/{id}"
  
  /auction/new:
    get:
      operationId: R403
      summary: 'R403: Show Auction Form'
      description: 'Show Auction Creation Form. Access: AUC'
      tags:
        - 'M04: Auctions'
      responses:
        '200':
          description: 'Show the Form'
   
    post:
       operationId: R404
       summary: 'R404: Create Auction Action'
       description: 'Create Auction. Access: AUC'
       tags:
        - 'M04: Auctions'

       requestBody:
        required: true
        content:
          application/x-www-form-urlencoded:
            schema:
              type: object
              properties:
                auction_name:
                  type: string
                description:
                  type: string
                starting_bid:
                  type: string
                category:
                  type: string
                ending_date:
                  type: string

       responses:
          "302":
            description: "Redirect after bidding."
            headers:
              Location:
                schema:
                  type: string
                examples:
                  302Success:
                    description: "Successful update!"
                    value: "/auction/{id}"
                  302Failure:
                    description: "Failed update."
                    value: "/auction/{id}"

  /auction/{id}/edit:
    put:
      operationId: R405
      summary: "R405: Edit Auction Page"
      description: "Edit Auction page. Access: AUC,MAN"
      tags:
        - "M04: Auctions"
      
      parameters:
        - in: path
          name: id_auction
          schema:
            type: integer
          required: true

      requestBody:
        required: true
        content:
          application/x-www-form-urlencoded:
            schema:
              type: object
              properties:
                auction_name:
                  type: string
                description:
                  type: string
                starting_bid:
                  type: string
                ongoing:
                  type: boolean
                ending_date:
                  type: string
                id_item:
                  type: integer

      responses:
        '302':
          description: 'Redirect after auction edit.'
          headers:
            Location:
              schema:
                type: string
              examples:
                302Success:
                  description: 'Auction Edit! Redirect to Auction page'
                  value: '/auction/{id}'
                302Failure:
                  description: 'Failed to edit auction. Redirect to auction page'
                  value: '/auction/{id}'
    
  /manager/{id}:
    get:
      operationId: R501
      summary: "R501: View Manager profile"
      description: "Show the individual user profile. Access: MAN"
      tags:
        - "M05: User and Auction Administration and Static pages"

      parameters:
        - in: path
          name: id_manager
          schema:
            type: integer
          required: true

      responses:
        "200":
          description: "Ok. Show Manager Profile UI"

  /:
    get:
      operationId: R502
      summary: "R502: View homepage"
      description: "Show Homepage. Access: PUB"
      tags:
        - "M05: User and Auction Administration and Static pages"

      responses:
        "200":
          description: "Ok. Show Homepage UI01"
    
  /FAQ:

    get:
      operationId: R503
      summary: "R503: View FAQ"
      description: "Show FAQ. Access: PUB"
      tags:
        - "M05: User and Auction Administration and Static pages"

      responses:
        "200":
          description: "Ok. Show FAQ UI"    

  /about:

    get:
      operationId: R504
      summary: "R504: View About"
      description: "Show About. Access: PUB"
      tags:
        - "M05: User and Auction Administration and Static pages"

      responses:
        "200":
          description: "Ok. Show About UI"  

  /contacts:

    get:
      operationId: R505
      summary: "R505: Contact Us Page"
      description: "Show Contacts. Access: PUB"
      tags:
        - "M05: User and Auction Administration and Static pages"

      responses:
        "200":
          description: "Ok. Show Contacts UI"  
  
  /user/{id}/ban:
    put:
      operationId: R506
      summary: "R506: Ban user Action"
      description: "Ban user. Access: MAN"
      tags:
        - "M05: User and Auction Administration and Static pages"
      
      parameters:
        - in: path
          name: id_user
          schema:
            type: integer
          required: true

      requestBody:
        required: true
        content:
          application/x-www-form-urlencoded:
            schema:
              type: object
              properties:
                isBanned:
                  type: boolean

      responses:
        '302':
          description: 'Redirect after comment removal.'
          headers:
            Location:
              schema:
                type: string
              examples:
                302Success:
                  description: 'User Banned Forever! Redirect to homepage'
                  value: '/'
                302Failure:
                  description: 'Failed to ban user. Redirect to user page'
                  value: '/user/{id_user}'

  /review/{id}/delete:
    delete:
      operationId: R507
      summary: "R507: Delete review Action"
      description: "Delete review. Access: MAN,USR"
      tags:
        - "M03: Reviews and Watchlist"
        - "M05: User and Auction Administration and Static pages"
      
      parameters:
        - in: path
          name: id_review
          schema:
            type: integer
          required: true

      responses:
        '302':
          description: 'Redirect after review removal.'
          headers:
            Location:
              schema:
                type: string
              examples:
                302Success:
                  description: 'Review Deleted! Redirect to homepage'
                  value: '/'
                302Failure:
                  description: 'Review Deleted. Redirect to review page'
                  value: '/reviews/{id_review}'
    
  /auction/{id}/delete:
    delete:
      operationId: R508
      summary: "R508: Ban Auction Page"
      description: "Ban Auction page. Access: MAN"
      tags:
        - "M05: User and Auction Administration and Static pages"
      
      parameters:
        - in: path
          name: id_auction
          schema:
            type: integer
          required: true

      responses:
        '302':
          description: 'Redirect after auction edit.'
          headers:
            Location:
              schema:
                type: string
              examples:
                302Success:
                  description: 'Auction Deleted! Redirect to Home page'
                  value: '/'
                302Failure:
                  description: 'Failed to Delete auction. Redirect to auction page'
                  value: '/auction/{id}'
```

---


## A8: Vertical prototype

This artificat shows the implemented features in this delivery and how to acess the vertical prototype.

### 1. Implemented Features

#### 1.1. Implemented User Stories

| User Story reference | Name                   | Priority                   | Description                   |
| -------------------- | ---------------------- | -------------------------- | ----------------------------- |
| US01                 | Sign-in | High | As a Guest, I want to authenticate into the system so that I can access privileged information.|
| US02                 | Sign-up | High | As a Guest, I want to register into the system so that I can authenticate myself into the system.|
| US11                 | See Home | High | As a User, I want to access the home page, so that I can see a brief presentation of the website.|
| US13                 | Check Current Bid | High| As a User I want to check the current bid of the auction, so I can check the price.|
 US14 | View Auction | High | As a User I want to see the auction page, to see all the information about the auction.|
 | US15 | See About | Medium | As a User, I want to access the about page, so that I can see a complete description of the website and its creators.|
| US16 | Check FAQs | Medium | As a User, I want to access the FAQs, so that I can get quick answers to common questions.|
| US17 | Consult Contacts | Medium | As a User, I want to access contacts, so that I can come in touch with the platform creators.|
| US18 | View Description | Medium | As a User I want to check a full description of the product, so I can check all the information about it.|
|US21 | Start Auction | High | As an Auctioneer I want to be able to start auctions, so I can put up items for auction.|
|US24 | Remove Auction | High | As an Auctioneer I want to be able to remove an auction if I don't want to sell the product anymore.|
| US31 | Bidding | High | As a Bidder I want to bid in auctions if I'm interested in buying a product.|
| US35 | View Profile | High | As a Bidder I want to be able to check my own profile, so I can see my personal information.|
| US36 | Edit Profile | High | As a Bidder I want to be able to edit my profile, so I can keep it updated.|
| US37 | Watch-list | Medium | As a Bidder I want to add items to the watch-list if I'm interested in them.|
| US41 | Cancel Auction | High | As a Manager I want to cancel inappropriate auctions, so that it doesn't disrespect the rules.|
| US42 | Ban User | High | As a Manager I want to ban users who disrespect the rules, so that I can keep a respectful environment.|
| US43 | Moderate Auction | High | As a Manager I want to be able to moderate the auctions, so that I can check if everything is going as it should, and change it, if needed.|

...

#### 1.2. Implemented Web Resources

#### Module M01: Authentication and Indivual Profile  

| Web Resource Reference | URL                            |
| ---------------------- | ------------------------------ |
| R101: Login Form        | /login |
| R102: Login Action      | /login |
| R103: Logout Action     | /logout |
| R104: Register Form     | /register |
| R105: Register Action   | /register |
| R106: View User Profile | /user/{id} |
| R107: Edit User Profile Action | /user/{id}/edit |

#### Module M02: Items  

| Web Resource Reference | URL                            |
| ---------------------- | ------------------------------ |
| R01: Web resource name | URL to access the web resource |

#### Module M03: Reviews and Watchlist

| Web Resource Reference | URL                            |
| ---------------------- | ------------------------------ |
| R301: View User watchlist Page | /watchlist/{id} |
| R302: Add auction to watchlist Action | /watchlist/{id}/add |
| R303: Delete auction from watchlist |  /watchlist/{id}/delete |
| R304: Add Review Action |  /review/new |


#### Module M04: Auctions

| Web Resource Reference | URL                            |
| ---------------------- | ------------------------------ |
| R401: View Auction Page        | /auction/{id} |
| R402: Make a Bid      | /auction/{id}/bid |
| R403: Show Create Auction Form | /auction/new
| R404: Create Auction Action | /auction/new
| R405: Edit Auction Page   | /auction/{id}/edit |

#### Module M05: User and Auction Administration and Static pages

| Web Resource Reference | URL                            |
| ---------------------- | ------------------------------ |
| R501: View Manager Profile        | /manager/{id} |
| R502: View Homepage       | / |
| R503: View FAQ            | /FAQ |
| R503: View About   | /About |
| R504: Contact Us Page   | /contacts |
| R505: Ban User Action   | /user/{id}/ban |
| R506: Ban Auction Action   | auction/{id}/delete |

### 2. Prototype

You can acess the vertical prototype [here](https://lbaw22132.lbaw.fe.up.pt/)

#### Credentials

#### User

| E-mail                 | Password                       |
| ---------------------- | ------------------------------ |
| example@admin.com      |  1234                                |


#### Manager 

| E-mail                 | Password                       |
| ---------------------- | ------------------------------ |
|  Harry_Warren3153@nanoff.biz | 1234                   |



The source code of the vertical prototype can be found [here](https://git.fe.up.pt/lbaw/lbaw2223/lbaw22132).
  


---


## Revision history

Changes made to the first submission:
1. Item 1
1. ..

***
GROUP22132, 8/11/2022

* Miguel Tavares, up202002811@up.pt (Editor)
* Gonçalo Ferreira, up202004761@up.pt
* Domingos Santos, up201906680@up.pt 
* João Félix , up202008867@up.pt