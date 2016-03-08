# Welcome to the caltech-curation wiki!

## h2 with datomic free, with lein repl

need to be user ec2-user

% cd /home/ec2-user/git/db/pseudoace

% lein repl

(require '[datomic.api :as d])

(def uri "datomic:free://localhost:4334/WS251")

(d/q '[:find ?c :in $ :where [?c :gene/id "WBGene00000001"]] (d/db (d/connect uri)))

- #{[936783907539893]}

## dynamodb version with datomic pro

### lein repl

% cd /home/ec2-user/git/ace-to-datomic/

% lein repl

(require '[datomic.api :as d])

(def uri "datomic:ddb://us-east-1/wormbase/WS252")

(d/q '[:find ?c :in $ :where [?c :gene/id "WBGene00000001"]] (d/db (d/connect uri)))

- #{[936783938416046]}

### rest api

query + args :  q=[:find ?c :in $ :where [?c :gene/id "WBGene00000001"]]&args=[:db/alias "dev/WS252"}]

need to urlencode

query urlencode : [:find ?c :in $ :where [?c :gene/id "WBGene00000001"]]        => %5B%3Afind%20%3Fc%20%3Ain%20%24%20%3Awhere%20%5B%3Fc%20%3Agene%2Fid%20%22WBGene00000001%22%5D%5D

args  urlencode : [:db/alias "dev/WS252"}]                                   => %5B%7B%3Adb%2Falias%20%22dev%2FWS252%22%7D%5D

becomes :       q=%5B%3Afind%20%3Fc%20%3Ain%20%24%20%3Awhere%20%5B%3Fc%20%3Agene%2Fid%20%22WBGene00000001%22%5D%5D&args=%5B%7B%3Adb%2Falias%20%22dev%2FWS252%22%7D%5D

can get with curl : curl "localhost:8000/api/query?q=%5B%3Afind%20%3Fc%20%3Ain%20%24%20%3Awhere%20%5B%3Fc%20%3Agene%2Fid%20%22WBGene00000001%22%5D%5D&args=%5B%7B%3Adb%2Falias%20%22dev%2FWS252%22%7D%5D"

