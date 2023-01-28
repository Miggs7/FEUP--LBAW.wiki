# EBD: Database Specification Component

## A4: Conceptual Data Model

In this artifact we have the UML class diagram containing the classes, associations, multiplicity and roles and bussiness rules not represented in it.

### 1. Class diagram

![lbaw](uploads/ab5a6352435805e90dbaa7cb34a817df/lbaw.png)

Figure 1: The UML Class Diagram.


### 2. Additional Business Rules
 
|Identifier|Name|Description|
|:---:|:---:|:---:|
|BR01|Deleted Client|When a Client(Auctioneer/Bidder) deletes his account, his actions won't be deleted.|
|BR02|Completed auction|When the auction is marked as complete(end date is reached) future bids are closed.|
|BR03|Bidding| Authenticated user cannot bid on their own auction.|
|BR04|Auction |An Auction is visible by logged and non logged users.|
|BR05|Bidding Values| Bids need to have a value greater than the greatest bid made for that auction or the initial price it's the first bid.|

## A5: Relational Schema, validation and schema refinement

In this artifact we have the Relation Schema, Domain and Schema validation of the proposed Database.

### 1. Relational Schema

| Relation reference | Relation Compact Notation                        |
| ------------------ | ------------------------------------------------ |
| R01                | manager(__id__, email __NN__ UK, name __NN__, password __NN__)  |
| R02                | user (__id__, email __NN__ UK, username __NN__ UK ,name __NN__, password __NN__, age __CK__ age >= 17, is_banned __DF__ FALSE) |
| R03                | auction(__id__,name __NN__, description __NN__, starting_bid,current_bid __CK__ current_bid>=starting_bid,starting_date __NN__ __DF__ Today,ending_date __CK__ ending_date >= starting_date , ongoing, item_id -> item __NN__) |
| R04                | item (__id__, name __NN__, description __NN__, id_bidder -> user) |
| R05                | review (__id__, author **NN**, comment __NN__, id_bidder->_user, id_auctioneer->_user) | 
| R06                | auction_list(__id_auctioneer__ -> user, __id_auction__ -> auction) | 
| R07                | watch_list(__id_bidder__ -> user, __id_auction__ -> auction) |
| R08                | manage(__id_manager__ -> manager, __id_bidder__ -> user) | 
| R09                | moderate(__id_manager__ -> manager, __id_auction__ -> auction) |
| R10                | notification(__id__, text __NN__ , date __NN__ __DF__ Today , type __IN__ notification_type, id_user -> user,id_auction->auction,id_review->review) |     
| R11                | category(__id__, name type __IN__ category_name __NN__) |
| R12                | auctions_category(__id_category__ -> category, __id_auction__ -> auction) 
| R13                | transaction(__id__, value __NN__ CK value > 0, type __IN__ transaction_type __NN__,id_bidder->user __NN__ ,id_auctioneer->user __NN__) |
| R14                | auction_image(__id__, link __NN__ , id_auction -> auction __NN__)
| R15                | bid (__id_bidder__ -> user , id_auction -> auction __NN__ , bid_value __NN__ )

Legend:
* NN - NOT NULL
* CK - CHECK
* UK - UNIQUE KEY
* DF - DEFAULT



Table 1: Relational Schema

### 2. Domains 

| Domain Name | Domain Specification           |
| ----------- | ------------------------------ |
| Today	      | DATE DEFAULT CURRENT_DATE      |
| notification_type    | ENUM ('Auction Status Notification', 'Review Notification') |
| transaction_type     | ENUM ('Sell', 'Buy', 'Deposit', 'Cash Out') |
| category_name        | ENUM ('Jewelry', 'Cars', 'Clothing', 'Furnitures', 'Memorabilia', 'Accessories', 'Other') |

### 3. Schema validation

| **TABLE R01**   | manager            |
| --------------  | ---                |
| **Keys**        | { id }, { email }  |
| **Functional Dependencies:** |       |
| FD0101          | id → {email, name, password} |
| FD0102          | email → {id,name,password} |
| **NORMAL FORM** | BCNF               |

| **TABLE R02**   | user               |
| --------------  | ---                |
| **Keys**        | { id }, { email },{username}  |
| **Functional Dependencies:** |       |
| FD0201          | id → {email, username,name, password,age,is_banned} |
| FD0202          | email → {id,name,username,password,age,is_banned} |
| FD0203          | username → {id,name,email,password,age,is_banned} |
| **NORMAL FORM** | BCNF               |


| **TABLE R03**   | bidder |
| --------------  | ---                |
| **Keys**        | { id_user } |
| **Functional Dependencies:** |   
| FD0301          | id_user -> {id_transaction} |
| **NORMAL FORM** | BCNF               |

| **TABLE R04**   | auctioneer |
| --------------  | ---                |
| **Keys**        | { id_user }|
| **Functional Dependencies:** |
| FD0401          | id_user -> {id_transaction} |
| **NORMAL FORM** | BCNF               |

| **TABLE R05**   | auction            |
| --------------  | ---                |
| **Keys**        | { id}              |
| **Functional Dependencies:** |       |
| FD0501          | id -> {name,description,start_bid,current_bid,starting_date,ending_date,ongoing,id_item} |
| **NORMAL FORM** | BCNF               |

| **TABLE R06**   | item               |
| --------------  | ---                |
| **Keys**        | { id}              |
| **Functional Dependencies:** |       |
| FD0601          | id -> {name,description,id_bidder} |
| **NORMAL FORM** | BCNF               |

| **TABLE R07**   | review                 |
| --------------  | ---                    |
| **Keys**        | {id}                   |
| **Functional Dependencies:** |           |
| FD0701          | id -> {author,comment,id_bidder,id_auctioneer} |
| **NORMAL FORM** | BCNF                   |

| **TABLE R08**   | auction_list |
| --------------  | ---                |
| **Keys**        | {id_auctioneer,id_auction}|
| **NORMAL FORM** | BCNF               |

| **TABLE R09**   | watch_list          |
| --------------  | ---                |
| **Keys**        | {id_manager,id_auction}|
| **NORMAL FORM** | BCNF               |

| **TABLE R10**   | manage       |
| --------------  | ---                |
| **Keys**        | {id_manager,id_bidder}|
| **NORMAL FORM** | BCNF               |

| **TABLE R11**   | moderate|
| --------------  | ---                |
| **Keys**        | {id_manager,id_auction}|
| **NORMAL FORM** | BCNF               |

| **TABLE R12**   | notification       |
| --------------  | ---                |
| **Keys**        | {id}        |
| FD1301          | id-> {text,date,type,id_user,id_auction,id_review}|
| **NORMAL FORM** | BCNF               |


| **TABLE R13**   | category           |
| --------------  | ---                |
| **Keys**        | {id}               |
| FD1301          | id-> {name,type} |  
| **NORMAL FORM** | BCNF               |

| **TABLE R14**   | auctions_category|
| --------------  | ---                |
| **Keys**        | {id_category,id_auction}|
| **NORMAL FORM** | BCNF               |

| **TABLE R15**   | transaction        |
| --------------  | ---                |
| **Keys**        | {id}|
| FD1501          | id-> {value,type}        |  
| **NORMAL FORM** | BCNF               |

| **TABLE R16**   | auction_image      |
| --------------  | ---                |
| **Keys**        | {id}               |
| FD1601          | id-> {name,link,id_auction}|  
| **NORMAL FORM** | BCNF               |

| **TABLE R17**   | bid|
| --------------  | ---                |
| **Keys**        | {id_bidder}               |
| FD1701          | id_bidder -> {id_auction,bid_value}|  
| **NORMAL FORM** | BCNF               |

As all relations schemas are in the Boyce-Codd Nromal(BNCF) and the relational schema is int it too, there's no need to refine the relations using normalisation.

---

## A6: Indexes, triggers, transactions and database population

In this artifact the have the Workload, Triggers, Transactions and Population of the proposed Database.

### 1. Database Workload
 
> A study of the predicted system load (database load).
> Estimate of tuples at each relation.

| **Relation reference** | **Relation Name** | **Order of magnitude**        | **Estimated growth** |
| ------------------ | ------------- | ------------------------- | -------- |
| R01                | manager              | 1k | 100/month |
| R02                | user                 | 10k | 100/day |
| R03                | bidder               | 10k | 1k/month |
| R04                | auctioneer           | 10k | 1k/month |
| R05                | auction              | 100k | 1k/month |
| R06                | item                 | 100k | 1k/month |
| R07                | review               | 1k | 100/month |
| R08               | auction_list          | 1k | 100/month |
| R09                | watch_list           | 1k | 100/month |
| R10               | manages              | 10k | 1k/month |
| R11                | moderates            | 10k | 1k/month |
| R12                | notifcation          | 1k | 100/month |
| R13                | category             | 10 | no growth |
| R14                | auctions_categories  | 10 | no growth |
| R15                | transaction          | 100k | 100/day |
| R16                | auction_image        | 10k | 1k/month |
| R17                | bid                  | 1000k | 1000/month |


### 2. Proposed Indices

#### 2.1. Performance Indices

| **Index**           | IDX01                                 |
| ---                 | ---                                    |
| **Relation**        | bid                                    |
| **Attribute**       | auction_id                             |
| **Type**            | Hash              |
| **Cardinality**     | medium |
| **Clustering**      | no|
| **Justification**   | If we use a query to get auction info during a bid, we will execute it very often; doesn't need range query support; cardinality is medium so it's a good candidate for clustering. |
| `SQL code`          | CREATE INDEX bid_auction ON bid USING hash(id_auction)                                      |


| **Index**           | IDX02                                  |
| ---                 | ---                                    |
| **Relation**        | bid                                |
| **Attribute**       | bid_value                              |
| **Type**            | Hash              |
| **Cardinality**     | medium |
| **Clustering**      | yes|
| **Justification**   | If we use a query to get how much the bidder bid, we will execute it ver often; doesn't need range query support; cardinality is medium so it's a good candidate for clustering.|
| `SQL code`           |  CREATE INDEX bid_v ON bid USING hash(bid_value)                                      |


| **Index**           | IDX03                                  |
| ---                 | ---                                    |
| **Relation**        | auction                                |
| **Attribute**       | "item_id"                              |
| **Type**            | Hash              |
| **Cardinality**     | medium |
| **Clustering**      | yes|
| **Justification**   | If we use a query to get item info in an auction, we will execute it ver often; doesn't need range query support; cardinality is medium so it's a good candidate for clustering.|
| `SQL code`           |  CREATE INDEX auction_item ON auction USING hash(id_item)|



#### 2.2. Full-text Search Indices 

| **Index**           | IDX04                                 |
| ---                 | ---                                    |
| **Relation**        | item                                   |
| **Attribute**       | name                                   |
| **Type**            | GiST               |
| **Clustering**      | no |
| **Justification**   | For a better performance in text based searches while searching items for name; GisT is better for dynamic data.|
| `SQL code`      | CREATE INDEX search_item ON item USING GIST (to_tsvector('english', name))                                  ||


### 3. Triggers

| **Trigger**      | TRIGGER01                            |
| ---              | ---                                    |
| **Description**  | Edit a review comment.|


```sql
DROP FUNCTION IF EXISTS edit_review_comment CASCADE;
CREATE FUNCTION edit_review_comment() RETURNS trigger AS
$BODY$
BEGIN
    UPDATE review SET comment = NEW.comment WHERE id = OLD.id;
    RETURN NEW;
END;
$BODY$
LANGUAGE plpgsql;

DROP TRIGGER IF EXISTS edit_review_comment on review CASCADE;
CREATE TRIGGER edit_review_comment
AFTER UPDATE ON review
FOR EACH ROW
EXECUTE PROCEDURE edit_review_comment();

```

| **Trigger**      | TRIGGER02                            |
| ---              | ---                                    |
| **Description**  | After reaching the set ending date, the auction will stop being ongoing.(BR02)|

```sql

DROP FUNCTION IF EXISTS auction_time_expired CASCADE;
CREATE FUNCTION auction_time_expired () RETURNS trigger AS
$BODY$
BEGIN
    IF(OLD.ending_date >= now()) THEN
        NEW.ongoing = 0;
    END IF;
    RETURN NEW;
END;
$BODY$
LANGUAGE plpgsql;

DROP TRIGGER IF EXISTS auction_time_expired on auction CASCADE;
CREATE TRIGGER auction_time_expired
BEFORE UPDATE ON auction
FOR EACH ROW
EXECUTE PROCEDURE auction_time_expired();


```

| **Trigger**      | TRIGGER03                            |
| ---              | ---                                    |
| **Description**  | Check if new bid is bigger than the current value, will only work if auction is ongoing (BR05). |

```sql
DROP FUNCTION IF EXISTS check_bid CASCADE;
CREATE FUNCTION check_bid () RETURNS trigger AS
$BODY$
BEGIN
    IF((NEW.current_bid >= OLD.current_bid) AND OLD.ongoing = TRUE) THEN
        RETURN NEW;
    END IF;
    RETURN OLD;
END;
$BODY$
LANGUAGE plpgsql;

DROP TRIGGER IF EXISTS check_bid on auction CASCADE;
CREATE TRIGGER check_bid
BEFORE UPDATE ON auction
FOR EACH ROW
EXECUTE PROCEDURE check_bid();


```

| **Trigger**      | TRIGGER04                           |
| ---              | ---                                    |
| **Description**  | Add auction to watch list after bidding. |

```sql
DROP FUNCTION IF EXISTS add_auction_to_watch_list CASCADE;
CREATE FUNCTION add_auction_to_watch_list() RETURNS trigger AS
$BODY$
BEGIN
    INSERT INTO watch_list VALUES (DEFAULT,NEW.id_bidder, NEW.id_auction);
    RETURN NEW;
END;
$BODY$
LANGUAGE plpgsql;

DROP TRIGGER IF EXISTS add_auction_to_watch_list on bid CASCADE;
CREATE TRIGGER add_auction_to_watch_list
AFTER INSERT ON bid
FOR EACH ROW
EXECUTE PROCEDURE add_auction_to_watch_list();

```

| **Trigger**      | TRIGGER05                            |
| ---              | ---                                    |
| **Description**  | Remove auction from watch_list after cancelling. |

```sql
DROP FUNCTION IF EXISTS remove_auction_from_watch_list CASCADE;
CREATE FUNCTION remove_auction_from_watch_list() RETURNS trigger AS
$BODY$
BEGIN
    DELETE FROM watch_list WHERE id_auction = OLD.id_auction;
    RETURN OLD;
END;
$BODY$
LANGUAGE plpgsql;

DROP TRIGGER IF EXISTS remove_auction_from_watch_list on bid CASCADE;
CREATE TRIGGER remove_auction_from_watch_list
AFTER DELETE ON bid
FOR EACH ROW
EXECUTE PROCEDURE remove_auction_from_watch_list();


```

### 4. Transactions
   

| TRAN01   | Add item and add it to an auction |
| --------------- | ----------------------------------- |
| Justification   | Add new item to items and then associate it to an auction.The isolation level is REPEATABLE READ because with it, transactions cannot modify the record |
| Isolation level | REPEATABLE READ|

```sql 
-- CREATE SQL TRANSACTION
BEGIN TRANSACTION;
SET TRANSACTION ISOLATION LEVEL REPEATABLE READ;

-- INSERT NEW ITEM INTO DATABASE

INSERT INTO item(id, name, description,"id_bidder") 
VALUES($id, $name, $description, $id_bidder);

INSERT INTO auction(id, name, description, "starting_date", "ending_date", current_bid, starting_bid, ongoing, "id_item") 
VALUES($id, $name, $description, $starting_date, $ending_date, $current_bid, $starting_bid, $ongoing, currval('item_id_seq'));

END TRANSACTION;    

COMMIT;
```

| TRAN02   | Update current bid on auction |
| --------------- | ----------------------------------- |
| Justification   | If an error occurs during the insertion of a new bid, a ROLLBACK is called to prevent the change of current_bid in the auction table. The isolation level is REPEATABLE READ because with it, transactions cannot modify the record |
| Isolation level | REPEATABLE READ|

```sql 
-- CREATE SQL TRANSACTION
BEGIN TRANSACTION;

SET TRANSACTION ISOLATION LEVEL REPEATABLE READ;

-- update current bid value in auction
UPDATE auction SET current_bid = $bid_value WHERE id = $id_auction;

--insert bid
INSERT INTO bid(id_bidder,id_auction,bid_value)
VALUES($id_bidder,$id_auction,$bid_value);

COMMIT;
```
## Annex A. SQL Code

### A.1. Database schema

The Database Creation Schema can be found here.

```sql
-----------------------------------------
-- Domain schema
-----------------------------------------

DROP DOMAIN IF EXISTS "Today";
CREATE DOMAIN "Today" AS date NOT NULL DEFAULT ('now'::text)::date;

-----------------------------------------
-- Drop old schema
-----------------------------------------

DROP TABLE IF EXISTS manager CASCADE;
DROP TABLE IF EXISTS _user CASCADE;
DROP TABLE IF EXISTS item CASCADE;
DROP TABLE IF EXISTS auction CASCADE;
DROP TABLE IF EXISTS payment CASCADE;
DROP TABLE IF EXISTS review CASCADE;
DROP TABLE IF EXISTS auction_list CASCADE;
DROP TABLE IF EXISTS watch_list CASCADE;
DROP TABLE IF EXISTS manage CASCADE;
DROP TABLE IF EXISTS moderate CASCADE;
DROP TABLE IF EXISTS notification CASCADE;
DROP TABLE IF EXISTS category CASCADE;
DROP TABLE IF EXISTS auction_category CASCADE;
DROP TABLE IF EXISTS auction_image CASCADE;
DROP TABLE IF EXISTS bid CASCADE;

-----------------------------------------
-- Types
-----------------------------------------
DROP TYPE IF EXISTS notification_type;
--DROP TYPE IF EXISTS transaction_type;
DROP TYPE IF EXISTS category_name;

CREATE TYPE notification_type AS ENUM  ('Auction Status Notification', 'Review Notification');
--CREATE TYPE transaction_type AS ENUM ('Sell', 'Buy', 'Deposit', 'Cash Out');
CREATE TYPE category_name AS ENUM ('Jewelry', 'Cars', 'Clothing', 'Furnitures', 'Memorabilia', 'Accessories', 'Games');

-----------------------------------------
-- Tables
-----------------------------------------

CREATE TABLE manager(
    id SERIAL PRIMARY KEY,
    email TEXT NOT NULL unique,
    name TEXT NOT NULL,
    password TEXT NOT NULL
);

CREATE TABLE _user(
    id SERIAL PRIMARY KEY,
    email TEXT NOT NULL unique,
	username TEXT NOT NULL UNIQUE,
    name TEXT NOT NULL,
    password TEXT NOT NULL,
    age INT,
    profile_picture TEXT,
    is_banned BOOLEAN DEFAULT FALSE,
    CONSTRAINT age CHECK (age >= 17)
);

CREATE TABLE auction(
    id SERIAL PRIMARY KEY,
    name TEXT NOT NULL,
    description TEXT NOT NULL,
    "starting_date" TIMESTAMP WITH TIME zone DEFAULT now() NOT NULL,
    "ending_date" TIMESTAMP WITH TIME zone DEFAULT now() NOT NULL,
    current_bid FLOAT,
    starting_bid FLOAT,
    ongoing BOOLEAN DEFAULT TRUE,
    CONSTRAINT current_bid check (current_bid>= starting_bid AND current_bid >= 0),
    CONSTRAINT starting_bid check (starting_bid>= 0),
    CONSTRAINT starting_date check (starting_date < ending_date)
);

CREATE TABLE payment(
    id SERIAL,
    value INTEGER NOT NULL,
    "id_bidder" INTEGER NOT NULL REFERENCES _user(id) ON DELETE CASCADE,
    "id_auctioneer" INTEGER NOT NULL REFERENCES _user(id) ON DELETE CASCADE,
    "id_auction" INT NOT NULL REFERENCES auction(id) ON DELETE CASCADE,
    CONSTRAINT pk_payment PRIMARY KEY (id,id_auction)
);

CREATE TABLE review(
    id SERIAL PRIMARY KEY,
	author INTEGER NOT NULL REFERENCES _user(id) ON DELETE CASCADE,
    comment TEXT NOT NULL,
    rating INTEGER NOT NULL,
    review_date TIMESTAMP WITH TIME zone DEFAULT now() NOT NULL,
    "id_bidder" INTEGER NOT NULL REFERENCES _user(id) ON DELETE CASCADE,
    "id_auctioneer" INTEGER NOT NULL REFERENCES _user(id) ON DELETE CASCADE,
    CONSTRAINT author CHECK (author = "id_bidder" OR author = "id_auctioneer"),
    CONSTRAINT rating CHECK (rating >= 1 AND rating <= 5)
);

CREATE TABLE auction_list(
    id SERIAL PRIMARY KEY,
    "id_auctioneer" INT NOT NULL REFERENCES _user(id) ON DELETE CASCADE,
    "id_auction" INT NOT NULL REFERENCES auction(id) ON DELETE CASCADE
);

CREATE TABLE watch_list(
    id SERIAL PRIMARY KEY,
    "id_bidder" INT NOT NULL REFERENCES _user(id) ON DELETE CASCADE,
    "id_auction" INT NOT NULL REFERENCES auction(id) ON DELETE CASCADE,
    CONSTRAINT user_watch_list UNIQUE (id_bidder,id_auction)
);

CREATE TABLE manage(
    id SERIAL PRIMARY KEY,
    "id_manager" INT NOT NULL REFERENCES manager(id) ON DELETE CASCADE,
    "id_bidder" INT NOT NULL REFERENCES _user(id) ON DELETE CASCADE
);

CREATE TABLE moderate(
    id SERIAL PRIMARY KEY,
    "id_manager" INT NOT NULL REFERENCES manager(id) ON DELETE CASCADE,
    "id_auction" INT NOT NULL REFERENCES auction(id) ON DELETE CASCADE
);

CREATE TABLE notification(
    id SERIAL PRIMARY KEY,
    "date" TIMESTAMP WITH TIME zone DEFAULT now() NOT NULL,
    text TEXT NOT NULL,
    type notification_type NOT NULL,
    "id_user" INT NOT NULL REFERENCES _user(id) ON DELETE CASCADE,
    "id_auction" INT REFERENCES auction(id) ON DELETE CASCADE,
    "id_review" INT REFERENCES review(id) ON DELETE CASCADE
);

CREATE TABLE category(
    id SERIAL PRIMARY KEY UNIQUE,
    type category_name NOT NULL
);

CREATE TABLE auction_category(
    id SERIAL PRIMARY KEY,
    "id_category" INT NOT NULL REFERENCES category(id) ON DELETE CASCADE,
    "id_auction" INT NOT NULL REFERENCES auction(id) ON DELETE CASCADE
);

CREATE TABLE auction_image(
    id SERIAL PRIMARY KEY UNIQUE,
    link TEXT NOT NULL UNIQUE,
    "id_auction" INT NOT NULL REFERENCES auction(id) ON DELETE CASCADE
);

CREATE TABLE bid(
    id SERIAL PRIMARY KEY,
    "id_bidder" INT NOT NULL REFERENCES _user(id) ON DELETE CASCADE,
    "id_auction" INT NOT NULL REFERENCES auction(id) ON DELETE CASCADE,
    bid_value FLOAT NOT NULL
);

-----------------------------------------
-- Populate
-----------------------------------------

INSERT INTO _user VALUES(DEFAULT,'Harry_Warren3153@nanoff.biz','gmcleoid0','Harry Warren','$2y$10$HfzIhGCCaxqyaIdGgjARSuOKAcm1Uy82YfLuNaajn6JrjLWy9Sj/W',40,DEFAULT);
INSERT INTO _user VALUES(DEFAULT,'Bree_Hepburn4560@bauros.biz','asmewin1','Bree Hepburn','$2y$10$HfzIhGCCaxqyaIdGgjARSuOKAcm1Uy82YfLuNaajn6JrjLWy9Sj/W',99,DEFAULT);
INSERT INTO _user VALUES(DEFAULT,'Tony_Wellington1196@naiker.biz','apoulden2','Tony Wellington','$2y$10$HfzIhGCCaxqyaIdGgjARSuOKAcm1Uy82YfLuNaajn6JrjLWy9Sj/W',90,DEFAULT);
INSERT INTO _user VALUES(DEFAULT,'Harvey_Briggs7652@corti.com','etraynor3','Harvey Briggs','$2y$10$HfzIhGCCaxqyaIdGgjARSuOKAcm1Uy82YfLuNaajn6JrjLWy9Sj/W',48,DEFAULT);
INSERT INTO _user VALUES(DEFAULT,'Allison_Appleton3129@twace.org','ghanvey4','Allison Appleton','$2y$10$HfzIhGCCaxqyaIdGgjARSuOKAcm1Uy82YfLuNaajn6JrjLWy9Sj/W',86,DEFAULT);
INSERT INTO _user VALUES(DEFAULT,'Benjamin_Vince3261@nickia.com','abickle5','Benjamin Vince','$2y$10$HfzIhGCCaxqyaIdGgjARSuOKAcm1Uy82YfLuNaajn6JrjLWy9Sj/W',92,DEFAULT);
INSERT INTO _user VALUES(DEFAULT,'Henry_Barrett1954@deons.tech','gmaisey6','Henry Barrett','$2y$10$HfzIhGCCaxqyaIdGgjARSuOKAcm1Uy82YfLuNaajn6JrjLWy9Sj/W',95,DEFAULT);
INSERT INTO _user VALUES(DEFAULT,'Rocco_Dunbar6506@bretoux.com','sgavahan7', 'Rocco Dunbar','$2y$10$HfzIhGCCaxqyaIdGgjARSuOKAcm1Uy82YfLuNaajn6JrjLWy9Sj/W',55,DEFAULT);
INSERT INTO _user VALUES(DEFAULT,'Cristal_Pearce6806@supunk.biz','sbolesma8','Cristal Pearce','$2y$10$HfzIhGCCaxqyaIdGgjARSuOKAcm1Uy82YfLuNaajn6JrjLWy9Sj/W',80,DEFAULT);
INSERT INTO _user VALUES(DEFAULT,'Chris_Johnson6157@guentu.biz','ggallelli9','Chris Johnson','$2y$10$HfzIhGCCaxqyaIdGgjARSuOKAcm1Uy82YfLuNaajn6JrjLWy9Sj/W',61,DEFAULT);
INSERT INTO _user VALUES(DEFAULT,'Daron_Baxter1161@ovock.tech','mwaytea','Daron Baxter','$2y$10$HfzIhGCCaxqyaIdGgjARSuOKAcm1Uy82YfLuNaajn6JrjLWy9Sj/W',36,DEFAULT);
INSERT INTO _user VALUES(DEFAULT,'William_Purvis4083@liret.org','mludyb','William Purvis','	$2y$10$HfzIhGCCaxqyaIdGgjARSuOKAcm1Uy82YfLuNaajn6JrjLWy9Sj/W',72,DEFAULT);
INSERT INTO _user VALUES(DEFAULT,'Lucas_Newman8198@nimogy.biz','awardesworthc','Lucas Newman','$2y$10$HfzIhGCCaxqyaIdGgjARSuOKAcm1Uy82YfLuNaajn6JrjLWy9Sj/W',28,DEFAULT);
INSERT INTO _user VALUES(DEFAULT,'Hailey_Stanley2818@corti.com','mhuied','Hailey Stanley','$2y$10$HfzIhGCCaxqyaIdGgjARSuOKAcm1Uy82YfLuNaajn6JrjLWy9Sj/W',93,DEFAULT);
INSERT INTO _user VALUES(DEFAULT,'Doug_Bailey1953@famism.biz','lfowlse','Doug Bailey','$2y$10$HfzIhGCCaxqyaIdGgjARSuOKAcm1Uy82YfLuNaajn6JrjLWy9Sj/W',53,DEFAULT);
INSERT INTO _user VALUES(DEFAULT,'Allison_Buckley3465@bulaffy.com','cscannellf','Allison Buckley','$2y$10$HfzIhGCCaxqyaIdGgjARSuOKAcm1Uy82YfLuNaajn6JrjLWy9Sj/W',19,DEFAULT);
INSERT INTO _user VALUES(DEFAULT,'Ramon_Adams1655@kideod.biz','hkeithg','Ramon Adams','$2y$10$HfzIhGCCaxqyaIdGgjARSuOKAcm1Uy82YfLuNaajn6JrjLWy9Sj/W',80,DEFAULT);
INSERT INTO _user VALUES(DEFAULT,'Chris_Wise1974@naiker.biz','hmanuellih','Chris Wise','$2y$10$HfzIhGCCaxqyaIdGgjARSuOKAcm1Uy82YfLuNaajn6JrjLWy9Sj/W',70,DEFAULT);
INSERT INTO _user VALUES(DEFAULT,'Cherish_Waterhouse4762@qater.org','bbrainsbyi','Cherish Waterhouse','$2y$10$HfzIhGCCaxqyaIdGgjARSuOKAcm1Uy82YfLuNaajn6JrjLWy9Sj/W',30,DEFAULT);
INSERT INTO _user VALUES(DEFAULT,'Wendy_Jennson1741@yahoo.com','jmcgawj','Wendy Jennson','$2y$10$HfzIhGCCaxqyaIdGgjARSuOKAcm1Uy82YfLuNaajn6JrjLWy9Sj/W',27,DEFAULT);

INSERT INTO manager VALUES(DEFAULT,'example@admin.com','Admin','$2y$10$HfzIhGCCaxqyaIdGgjARSuOKAcm1Uy82YfLuNaajn6JrjLWy9Sj/W');
INSERT INTO manager VALUES(DEFAULT,'Marvin_Marshall2818@typill.biz','Marvin Marshall','$2y$10$HfzIhGCCaxqyaIdGgjARSuOKAcm1Uy82YfLuNaajn6JrjLWy9Sj/W');
INSERT INTO manager VALUES(DEFAULT,'Lauren_Reyes2900@irrepsy.com','Lauren Reyes','$2y$10$HfzIhGCCaxqyaIdGgjARSuOKAcm1Uy82YfLuNaajn6JrjLWy9Sj/W');
INSERT INTO manager VALUES(DEFAULT,'Mike_Lee7536@ubusive.com','Mike Lee','$2y$10$HfzIhGCCaxqyaIdGgjARSuOKAcm1Uy82YfLuNaajn6JrjLWy9Sj/W');

INSERT INTO category VALUES(DEFAULT, 'Clothing');
INSERT INTO category VALUES(DEFAULT, 'Games');
INSERT INTO category VALUES(DEFAULT, 'Cars');
INSERT INTO category VALUES(DEFAULT, 'Jewelry');
INSERT INTO category VALUES(DEFAULT, 'Furnitures');
INSERT INTO category VALUES(DEFAULT, 'Accessories');
INSERT INTO category VALUES(DEFAULT, 'Memorabilia');

INSERT INTO auction VALUES(DEFAULT,'Black T-shirt','Quality Shirt', DEFAULT, 'Monday, January 10, 2023 5:58 PM',10, 10,DEFAULT);
INSERT INTO auction_image VALUES(DEFAULT, '/images/auction/auction1.png',1);
INSERT INTO auction_category VALUES(DEFAULT,1, 1);

INSERT INTO auction VALUES(DEFAULT,'Jacket', 'Nice Jacket',DEFAULT, 'Monday, January 10, 2023 5:58 PM', 30, 30,DEFAULT);
INSERT INTO auction_image VALUES(DEFAULT, '/images/auction/auction2.png',2);
INSERT INTO auction_category VALUES(DEFAULT,1, 2);

INSERT INTO auction VALUES(DEFAULT,'Suit', 'Very Stylish',DEFAULT, 'Monday, January 10,, 2023 8:42 PM',100, 100,DEFAULT);
INSERT INTO auction_image VALUES(DEFAULT, '/images/auction/auction3.jpg',3);
INSERT INTO auction_category VALUES(DEFAULT,1, 3);

INSERT INTO auction VALUES(DEFAULT,'Super Mario 64','A very nice classic', DEFAULT, 'Monday, January 10, 2023 5:58 PM',30, 30,DEFAULT);
INSERT INTO auction_image VALUES(DEFAULT, '/images/auction/auction4.jpg',4);
INSERT INTO auction_category VALUES(DEFAULT,2, 4);

INSERT INTO auction VALUES(DEFAULT,'Yakuza 0','A modern classic', DEFAULT, 'Monday, January 10, 2023 5:58 PM',10, 10,DEFAULT);
INSERT INTO auction_image VALUES(DEFAULT, '/images/auction/auction5.png',5);
INSERT INTO auction_category VALUES(DEFAULT,2, 5);

INSERT INTO auction VALUES(DEFAULT,'Pokemon HeartGold','Rare game', DEFAULT, 'Monday, January 10, 2023 5:58 PM',100, 100,DEFAULT);
INSERT INTO auction_image VALUES(DEFAULT, '/images/auction/auction6.jpg',6);
INSERT INTO auction_category VALUES(DEFAULT,2, 6);

INSERT INTO auction VALUES(DEFAULT,'Toyota AE86','Initial D', DEFAULT, 'Monday, January 10, 2023 5:58 PM',9876, 9876,DEFAULT);
INSERT INTO auction_image VALUES(DEFAULT, '/images/auction/auction7.jpg',7);
INSERT INTO auction_category VALUES(DEFAULT,3, 7);

INSERT INTO auction VALUES(DEFAULT,'Tesla','Electric Car', DEFAULT, 'Monday, January 10, 2023 5:58 PM',50000, 50000,DEFAULT);
INSERT INTO auction_image VALUES(DEFAULT, '/images/auction/auction8.png',8);
INSERT INTO auction_category VALUES(DEFAULT,3, 8);

INSERT INTO auction VALUES(DEFAULT,'Ferrari','Luxury Car', DEFAULT, 'Monday, January 10, 2023 5:58 PM',400000, 400000,DEFAULT);
INSERT INTO auction_image VALUES(DEFAULT, '/images/auction/auction9.png',9);
INSERT INTO auction_category VALUES(DEFAULT,3, 9);

INSERT INTO auction VALUES(DEFAULT,'Ring','Made of Iron', DEFAULT, 'Monday, January 10, 2023 5:58 PM',25, 25,DEFAULT);
INSERT INTO auction_image VALUES(DEFAULT, '/images/auction/auction10.jpg',10);
INSERT INTO auction_category VALUES(DEFAULT,4,10);

INSERT INTO auction VALUES(DEFAULT,'Bracelet','Made of Pearls', DEFAULT, 'Monday, January 10, 2023 5:58 PM',10, 10,DEFAULT);
INSERT INTO auction_image VALUES(DEFAULT, '/images/auction/auction11.jpg',11);
INSERT INTO auction_category VALUES(DEFAULT,4, 11);
INSERT INTO auction_category VALUES(DEFAULT,6, 11);

INSERT INTO auction VALUES(DEFAULT,'Couch','Very Comfortable', DEFAULT, 'Monday, January 10, 2023 5:58 PM',200, 200,DEFAULT);
INSERT INTO auction_image VALUES(DEFAULT, '/images/auction/auction12.png',12);
INSERT INTO auction_category VALUES(DEFAULT,5, 12);

INSERT INTO auction VALUES(DEFAULT,'Office Chair','For long work', DEFAULT, 'Monday, January 10, 2023 5:58 PM',100, 100,DEFAULT);
INSERT INTO auction_image VALUES(DEFAULT, '/images/auction/auction13.png',13);
INSERT INTO auction_category VALUES(DEFAULT,5, 13);

INSERT INTO auction VALUES(DEFAULT,'Closet','Very Spaceful', DEFAULT, 'Monday, January 10, 2023 5:58 PM',150, 150,DEFAULT);
INSERT INTO auction_image VALUES(DEFAULT, '/images/auction/auction14.png',14);
INSERT INTO auction_category VALUES(DEFAULT,5, 14);

INSERT INTO auction VALUES(DEFAULT,'Charizard Card','Rare Card', DEFAULT, 'Monday, January 10, 2023 5:58 PM',500, 500,DEFAULT);
INSERT INTO auction_image VALUES(DEFAULT, '/images/auction/auction15.jpg',15);
INSERT INTO auction_category VALUES(DEFAULT,7, 15);

INSERT INTO auction VALUES(DEFAULT,'Pikachu Card','Common Card', DEFAULT, 'Monday, January 10, 2023 5:58 PM',10, 10,DEFAULT);
INSERT INTO auction_image VALUES(DEFAULT, '/images/auction/auction16.jpg',16);
INSERT INTO auction_category VALUES(DEFAULT,7, 16);

INSERT INTO auction VALUES(DEFAULT,'Squirtle Card','Common Card', DEFAULT, 'Monday, January 10, 2023 5:58 PM',15, 15,DEFAULT);
INSERT INTO auction_image VALUES(DEFAULT, '/images/auction/auction17.jpg',17);
INSERT INTO auction_category VALUES(DEFAULT,7, 17);

INSERT INTO auction_list VALUES(DEFAULT,6, 1);
INSERT INTO auction_list VALUES(DEFAULT,7, 2);
INSERT INTO auction_list VALUES(DEFAULT,2, 3);
INSERT INTO auction_list VALUES(DEFAULT,5, 4);
INSERT INTO auction_list VALUES(DEFAULT,10, 5);
INSERT INTO auction_list VALUES(DEFAULT,11, 6);
INSERT INTO auction_list VALUES(DEFAULT,15, 7);
INSERT INTO auction_list VALUES(DEFAULT,13, 8);
INSERT INTO auction_list VALUES(DEFAULT,12, 9);
INSERT INTO auction_list VALUES(DEFAULT,2, 10);
INSERT INTO auction_list VALUES(DEFAULT,5, 11);
INSERT INTO auction_list VALUES(DEFAULT,1, 12);
INSERT INTO auction_list VALUES(DEFAULT,7, 13);
INSERT INTO auction_list VALUES(DEFAULT,9, 14);
INSERT INTO auction_list VALUES(DEFAULT,10, 15);
INSERT INTO auction_list VALUES(DEFAULT,11, 16);
INSERT INTO auction_list VALUES(DEFAULT,12, 17);

INSERT INTO manage VALUES(DEFAULT,1, 3);
INSERT INTO manage VALUES(DEFAULT,2, 1);

INSERT INTO moderate VALUES(DEFAULT,1, 2);
INSERT INTO moderate VALUES(DEFAULT,2, 1);

INSERT INTO watch_list VALUES(DEFAULT,1, 1);
```


## Revision history

Changes made to the first submission:
1. Changed some details in population and creation
1. Fixed TRIGGER02 and TRIGGER03
1. Added PKs to many-to-many tables in create and populate
1. Fixed Tables Redudancy
1. FIXED TRIGGER 04
1. Some tables were given new columns
1. Bussiness rule about deleted accounts changed

***
GROUP22132, 8/10/2022

* Miguel Tavares, up202002811@up.pt (Editor)
* Gonçalo Ferreira, up202004761@up.pt
* Domingos Santos, up201906680@up.pt 
* João Félix , up202008867@up.pt