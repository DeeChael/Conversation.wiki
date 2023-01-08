# Objects
## Conversation
To create a new Conversation
```java
ConversationBuilder builder = Conversation.of();
ConversationBuilder builder2 = ConversationAPI.newConversation();
Conversation conversation = builder.build();
```
Modify the content of the conversation
```java
builder.text(Component.text("Hello, traveller!")); // Set the words which will be spoken by the npc
builder.name(Component.text("Old Man").color(NamedTextColor.GOLD)); // Set the name of the npc
builder.node(...); // Append nodes
builder.waiting(1); // Set how many seconds to wait for showing next nodes
```
## Node
To create a new Node
```java
NodeBuilder builder = Node.of();
NodeBuilder builder2 = ConversationAPI.newNode();
Node node = builder.build();
```
Modify the content of the node
```java
builder.text(Component.text("Hello, traveller!")); // Set the words which will be spoken by the npc
builder.sub(...); // Append sub nodes
builder.button(...); // Set button
builder.waiting(1); // Set how many seconds to wait for showing next nodes
```
## Button
To create a new Button
```java
ButtonBuilder builder = Button.of();
ButtonBuilder builder2 = ConversationAPI.newButton();
Button button = builder.build();
```
Modify the content of the button
```java
builder.text(Component.text("[Give Me Apples]").color(NamedTextColor.RED)); // Set the name of the button
builder.hover(Component.text("Click to get apples").color(NamedTextColor.YELLOW)); // Set the hover text of the button
builder.executor(event -> {
    Player player = event.player(); // Get the clicker
    // Do sth here
}); // Set the executor of the button
```
# Start conversation
```java
Conversation conversation = ...;
conversation.start(player);
```