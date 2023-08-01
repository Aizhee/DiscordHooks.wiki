## Getting Started

To use this library in your Android project, follow these steps:

1. Add the library to your project:


- Add the [jitpack.io](https://jitpack.io) repository to your project's level `build.gradle`:
    ```groovy
    allprojects {
        repositories {
            // ... more repos
            maven { url "https://jitpack.io" }
        }
    }
    ```
   or if you are using `settings.gradle`:
    ```groovy
    dependencyResolutionManagement {
        repositoriesMode.set(RepositoriesMode.FAIL_ON_PROJECT_REPOS)
        repositories {
            // ... more repos
            maven { url "https://jitpack.io" }
        }
    }
    ```
- Add the dependency to your module's `build.gradle` file:
    ```groovy
    dependencies {
       implementation 'com.github.Aizhee:DiscordHooks:1.0'
    }
    ```

2. Add the necessary dependencies:
   - Ensure you have the OkHttp and Json library in your project's dependencies.

3. Initialize the DiscordWebhookSender:
   - Create an instance of the DiscordWebhookSender class.

4. Sending a Discord webhook message with a simple text content:
   - Call the `sendWebhook()` method, passing the webhook URL and a `DiscordWebhookMessage` object with the desired text content.

5. Sending a Discord webhook message with an embed:
   - Create a `DiscordEmbed` object with the required elements such as author, title, description, etc.
   - Add the `DiscordEmbed` object to a `DiscordWebhookMessage` object and call the `sendWebhook()` method.

## Usage

### Sending a Simple Text Message
For kotlin:
```kotlin
val webhookUrl = "https://discord.com/api/webhooks/your_webhook_id/your_webhook_token"
val message = DiscordWebhookSender.DiscordWebhookMessage(content = "Hello, this is a simple text message.")
DiscordWebhookSender.sendWebhook(webhookUrl, message)
```
For Java:
```java
String webhookUrl = "https://discord.com/api/webhooks/your_webhook_id/your_webhook_token";
DiscordWebhookSender.DiscordWebhookMessage message = new DiscordWebhookSender.DiscordWebhookMessage();
message.setContent("Hello, this is a simple text message.");
DiscordWebhookSender.sendWebhook(webhookUrl, message);
```

### Sending a Rich Embed Message
For Kotlin:
```kotlin
val webhookUrl = "https://discord.com/api/webhooks/your_webhook_id/your_webhook_token"
val author = DiscordWebhookSender.EmbedAuthor("John Doe", "https://example.com", "https://example.com/avatar.png")
val field1 = DiscordWebhookSender.EmbedField("Field 1", "Value 1", true)
val field2 = DiscordWebhookSender.EmbedField("Field 2", "Value 2", true)
val fields = listOf(field1, field2)
val embed = DiscordWebhookSender.DiscordEmbed(
    author = author,
    title = "Rich Embed Title",
    description = "This is a rich embed message with fields.",
    color = 16711680, // Decimal color code for red: 255 Red, 0 Green, 0 Blue
    fields = fields
)
val message = DiscordWebhookSender.DiscordWebhookMessage(embeds = listOf(embed))
DiscordWebhookSender.sendWebhook(webhookUrl, message)
```
For Java:
```java
String webhookUrl = "https://discord.com/api/webhooks/your_webhook_id/your_webhook_token";
DiscordWebhookSender.EmbedAuthor author = new DiscordWebhookSender.EmbedAuthor("John Doe", "https://example.com", "https://example.com/avatar.png");
DiscordWebhookSender.EmbedField field1 = new DiscordWebhookSender.EmbedField("Field 1", "Value 1", true);
DiscordWebhookSender.EmbedField field2 = new DiscordWebhookSender.EmbedField("Field 2", "Value 2", true);
List<DiscordWebhookSender.EmbedField> fields = new ArrayList<>();
fields.add(field1);
fields.add(field2);
DiscordWebhookSender.DiscordEmbed embed = new DiscordWebhookSender.DiscordEmbed();
embed.setAuthor(author);
embed.setTitle("Rich Embed Title");
embed.setDescription("This is a rich embed message with fields.");
embed.setColor(16711680); // Decimal color code for red: 255 Red, 0 Green, 0 Blue
embed.setFields(fields);

DiscordWebhookSender.DiscordWebhookMessage message = new DiscordWebhookSender.DiscordWebhookMessage();
List<DiscordWebhookSender.DiscordEmbed> embeds = new ArrayList<>();
embeds.add(embed);
message.setEmbeds(embeds);

DiscordWebhookSender.sendWebhook(webhookUrl, message);
```

## Data Classes

### `DiscordEmbed`

Represents a Discord Embed containing rich content.

| Parameter     | Type                     | Description                                                                                                                                                                         |
|---------------|--------------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| author        | `EmbedAuthor?`           | The [EmbedAuthor](#embedauthor) of the embed.                                                                                                                                       |
| title         | `String?`                | The title of the embed.                                                                                                                                                            |
| url           | `String?`                | The URL of the embed. If specified, the title becomes a hyperlink.                                                                                                                 |
| description   | `String?`                | The main text content of the embed.                                                                                                                                                |
| color         | `Int?`                   | The color code of the embed. Use the Decimal numeral system, not Hexadecimal. You may use this [converter](https://www.binaryhexconverter.com/hex-to-decimal-converter) to find the equivalent of your hex code                                                                                                          |
| fields        | `List<EmbedField>?`      | An array of [EmbedField](#embedfield) objects containing additional information in the form of fields.                                                                              |
| thumbnail     | `EmbedThumbnail?`        | The [EmbedThumbnail](#embedthumbnail) of the embed, typically a small image associated with the content.                                                                           |
| image         | `EmbedImage?`            | The [EmbedImage](#embedimage) of the embed, typically a larger image associated with the content.                                                                                  |
| footer        | `EmbedFooter?`           | The [EmbedFooter](#embedfooter) of the embed, typically used for credits or attributions.                                                                                          |

### `EmbedAuthor`

Represents the Author of an embed.

| Parameter     | Type         | Description                                                                                                                                                         |
|---------------|--------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| name          | `String`     | The name of the author.                                                                                                                                             |
| url           | `String?`    | The URL of the author. If specified, the name becomes a hyperlink.                                                                                                  |
| iconUrl       | `String?`    | The URL of the author's icon.                                                                                                                                       |

### `EmbedField`

Represents a Field in an embed.

| Parameter     | Type       | Description                                                                                                                                                         |
|---------------|------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| name          | `String`   | The name of the field.                                                                                                                                              |
| value         | `String`   | The value of the field.                                                                                                                                             |
| inline        | `Boolean`  | If true, the field will be displayed in the same line as other fields (max 3 in a line).                                                                           |

### `EmbedThumbnail`

Represents the Thumbnail of an embed.

| Parameter     | Type       | Description                                                                                                                                                         |
|---------------|------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| url           | `String`   | The URL of the thumbnail image.                                                                                                                                     |

### `EmbedImage`

Represents the Image of an embed.

| Parameter     | Type       | Description                                                                                                                                                         |
|---------------|------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| url           | `String`   | The URL of the image.                                                                                                                                               |

### `EmbedFooter`

Represents the Footer of an embed.

| Parameter     | Type       | Description                                                                                                                                                         |
|---------------|------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| text          | `String`   | The text of the footer. It does not support Markdown.                                                                                                               |
| iconUrl       | `String?`  | The URL of the footer's icon.                                                                                                                                       |

### `DiscordWebhookMessage`

Represents a Discord Webhook Message.

| Parameter     | Type              | Description                                                                                                                                                         |
|---------------|-------------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| username      | `String?`         | Overrides the default username of the webhook.                                                                                                                      |
| avatarUrl     | `String?`         | Overrides the default avatar of the webhook.                                                                                                                        |
| content       | `String?`         | The simple text message to be sent. Limited to 2000 characters.                                                                                                     |
| embeds        | `List<DiscordEmbed>?` | An array of [DiscordEmbed](#discordembed) objects, representing rich embeds to be included in the message.                                                           
