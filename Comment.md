The Comment structure is returned by the [[Comments]] functions. They represent comments associated with mods.

```c++
class Comment
{
public:
    u32 id;
    u32 mod_id;
    u32 date_added;
    u32 reply_id;
    u32 karma;
    u32 karma_guest;
    std::string replay_position;
    std::string content;
    User submitted_by;

    void initialize(ModioComment modio_comment);
    json toJson();
};
```

API schema: [Comment Object](https://docs.mod.io/#comment-object)

C compatible base object: [[ModioComment]]

| Name | Type | Description |
| ---- | ---- | ----------- |
| id             | `u32` | Unique id of the comment. |
| mod_id         | `u32` | Unique id of the parent mod. |
| date_added     | `u32` | Unix timestamp of date the comment was posted. |
| reply_id       | `u32` | Id of the parent comment this comment is replying to (can be 0 if the comment is not a reply). |
| karma          | `i32` | Karma received for the comment (can be postive or negative). |
| karma_guest    | `i32` | Karma received for guest comments (can be postive or negative). |
| reply_position | `std::string` | Levels of nesting in a comment thread. |
| content        | `std::string` | Contents of the comment. |
| submitted_by   | `User` | Contains [[User]] data. |