# Conventions and Embedded data spec

## Label Conventions

### Column Labels

HuBoard uses labels to control the task columns you can <a name="labels-explained" href="Home#labels-explained">read more here </a> 

To move a card remove the old column label and add the desired label


## Embedded data

HuBoard uses an embedded json object to add features such columns ordering and custom statuses like `blocked` and `ready`

The embedded data is hidden with html comments so they don't appear in any views on GitHub or HuBoard

``` html
<!---
@huboard:{"order":91.0,"custom_state":"blocked"}
-->
```

If you want to modify or add functionality to the embedded data hash the relavant method is located in the [Card module](https://github.com/rauhryan/huboard/blob/master/lib/bridge/github/issues.rb#L176-L195)

```
      def embed_data(data = nil)
        r = /@huboard:(.*)/
        if !data
          match = r.match(self.body || "")
          return { order: self.number } if match.nil?

          begin
            return JSON.load(match[1])
          rescue
            return { order: self.number }
          end
        else
          _data = embed_data
          if r.match self.body
            self.body = self.body.to_s.gsub /@huboard:.*/, "@huboard:#{JSON.dump(_data.merge(data))}"
          else
            self.body = self.body.to_s.concat  "\r\n\r\n<!---\r\n@huboard:#{JSON.dump(data)}\r\n-->\r\n" 
          end
        end
      end
```

changes to the json should be merged `into` the data object. 

Official keys use by the HuBoard UI are currently `order`, `milestone_order`, and `custom_state` and should **NOT** be alter or changed by third party extensions because HuBoard is not notified of these changes and the HuBoard UI will be out of sync.

HuBoard has reserved the `external` key for third party tools that would like to extend the embedded meta data and all your external data should be namespaced under a single key. 

For example

``` html
<!---
@huboard:{"order":91.0,"custom_state":"blocked", "external":{"huboardFlow":{"review_status":"inReview"}}}
-->
```
