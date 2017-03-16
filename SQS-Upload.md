## SQS Data Ingestion

The mParticle platform can receive large volumes of data sent to an [Amazon SQS](https://aws.amazon.com/sqs/) queue - use this page to learn how to do so with the objects provided in the mParticle Ruby SDK.

### 1. AWS SDK Setup

In order to post messages to an SQS queue you'll need to be familiar with the AWS gem. You can [read more about it here](http://docs.aws.amazon.com/sdk-for-ruby/v2/developer-guide/quick-start-guide.html), or jump to the code samples below.

### 2. AWS Authentication

In order to support cross-account access, you must setup an IAM role, and a user/credentials with the permission to assume that role. mParticle will then grant access to the role.

1. [Create an IAM role](http://docs.aws.amazon.com/IAM/latest/UserGuide/id_roles_create.html)
2. [Edit or create a new policy for a user to assume the role](http://docs.aws.amazon.com/IAM/latest/UserGuide/id_roles_use_permissions-to-switch.html)
3. The AWS SDK has the ability to automatically assume the role you created. You can configure the profile to use as in this example:

    ```
    # In ~/.aws/credentials:
    [example-user]
    aws_access_key_id=foo
    aws_access_key_id=bar

    # In ~/.aws/config
    # specify the role you created as the role_arn
    [profile crossaccount-example]
    role_arn=arn:aws:iam:...
    source_profile=example-user
    ```

4. Send the full ARN of the role to mParticle, and we will provide you with an SQS URL to use.
5. Once you have sent in an initial `Batch`, notify mParticle to have the sender ID for your SQS role authenticated for your mParticle Workspace

### 3. Constructing a `Batch`

SQS data ingestion allows you to send lists of `Batch` objects, or singular `Batch` objects, following the same schema as our HTTP server-to-server API. Use the models provided by the Ruby SDK to construct your `Batch` objects before serializing them for transmission to AWS.

**Set the `api_key` property of each `Batch`** to assign it to an mParticle _Input_, as well as the `environment` property:

```ruby
batch = MParticle::Batch.new
# THIS IS REQUIRED FOR SQS
batch.api_key = 'REPLACE ME'
batch.environment = 'development'
```

 - Contact to mParticle's implementation team and consult your mParticle data plan to determine which events, user attributes, device or user identities, and other Batch properties to include in your upload. 

 - Similar to the mParticle HTTP server-to-server API, you may send a single `Batch` object or a list of `Batch` objects in a single SQS message.

### 4. Serialize and Transmit to SQS

#### Serialize the `Batch` objects into a JSON message

```ruby
# Include multiple batches per upload 
batches = [batch]

# or just send a single batch
# batches = batch

# Serialize the upload - SQS allows for up to 256KB per message
message = MParticle::ApiClient.object_to_json(batches)
```

#### Retrieve a reference to the queue

Using the profile you set up in `~/.aws/config` above, grab a reference to the mParticle queue:

```ruby
require 'aws-sdk'

credentials = Aws::SharedCredentials.new(profile_name: 'crossaccount-example')
sqs = Aws::SQS::Client.new(credentials: credentials)

# mParticle to provide the queue url
queue_url = 'REPLACE ME'
```

#### Upload the message

mParticle requires the following SQS message attributes to be included with each message:

| Key               | Value             | Data Type |
|-------------------|-------------------|-----------|
| `message-type`    | `s2sbatch`        | `String`  |
| `message-format`  | `json/text`       | `String`  |
| `message-version` | `2` | `String`  |

```ruby
resp = client.send_message({
  queue_url: queue
  message_body: message
  message_attributes: {
    "message-type" => {
      string_value: "s2sbatch",
      data_type: "String"
    },
    "message-format" => {
      string_value: "json/text",
      data_type: "String"
    },
    "message-version" => {
      string_value: "2",
      data_type: "String"
    },
  }
})
```

### Full Code Sample

```ruby
# follow the AWS SDK Quickstart to set up your environment: http://docs.aws.amazon.com/sdk-for-ruby/v2/developer-guide/quick-start-guide.html
import aws-sdk, mparticle

batch = MParticle::Batch.new
batch.api_key = 'REPLACE ME'
batch.environment = 'development'

# construct a batch object per user
app_event = MParticle::AppEvent.new
app_event.event_name = 'Hello world'
app_event.custom_event_type = 'navigation'

batch.events = [MParticle::SessionStartEvent.new, app_event, MParticle::SessionEndEvent.new]
batch.events = [SessionStartEvent(), app_event, SessionEndEvent()]
batch.user_attributes = {'eyes' => 'brown','favorite_sports' => ['football','tennis']}

# include multiple batches per upload 
batches = [batch]

# or just send a single batch
# batches = batch

# Serialize the upload - SQS allows for up to 256KB per message
require 'aws-sdk'

credentials = Aws::SharedCredentials.new(profile_name: 'crossaccount-example')
sqs = Aws::SQS::Client.new(credentials: credentials)

# mParticle to provide the queue url
queue_url = 'REPLACE ME'

message = MParticle::ApiClient.object_to_json(batch)

resp = client.send_message({
  queue_url: queue_url
  message_body: message
  message_attributes: { #these attributes are required
    "message-type" => {
      string_value: "s2sbatch",
      data_type: "String"
    },
    "message-format" => {
      string_value: "json/text",
      data_type: "String"
    },
    "message-version" => {
      string_value: "2",
      data_type: "String"
    },
  }
})
```