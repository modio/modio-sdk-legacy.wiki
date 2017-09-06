# Initialization

    modworks::SDK::SDK(int game_id, string api_key)

| Name | Type | Description |
| ---- | ---- | ----------- |
| game_id | int | Your game unique identifier |
| api_key | string | Your game unique API key, grab this from your game edition form on the [mod.works](http://mod.works) website |

SDK constructor, initializes a modworks::SDK object to access API functionality.

**Example:**

    modworks::SDK mworks = new modworks::SDK(/*game_id*/7, /*api_key*/"e91c01b8882f4affeddd56c96111977b");

# Authtentication

## Email Request

    void SDK::emailRequest(string email, function< void(int response) > callback)

| Name | Type | Description |
| ---- | ---- | ----------- |
| email | string | User's email for login |
| callback | function< void(int response) > | Function to be called once the process finished |

Requests a 5-digit security code to be sent via email. Once the user inserts the code `emailExchange` function should be called after to complete the authentication process.

**Example:**

    void onEmailRequest(int result)
    {
      if(result == 200)
      {
        //Email requested successfully
      }
    }

    [...]

    mworks->emailRequest("ahmed.hn.43@gmail.com",&onEmailRequest);

## Email Exchange

    void SDK::emailExchange(string security_code, function< void(int) > callback)

| Name | Type | Description |
| ---- | ---- | ----------- |
| security_code | string | 5-digit code sent to users via email when `emailRequest` was called |
| callback | function<void(int)> | Function called once the process finished |

Exchanges the 5-digit code for an authentication token. The token is handled internally by the SDK.

**Example:**

    void onExchange(int result)
    {
      if(result == 200)
      {
        //Email exchanged successfully
      }
    }

    [...]

    mworks->emailExchange("50AD4",&onExchange);

# Mods

## Add

    void SDK::addMod(string name, string homepage, string summary, string logo_path,
                     string directory_path, string version, string changelog,
                     function<void(int, Mod*)> callback)

| Name | Type | Description |
| ---- | ---- | ----------- |
| name | string |  |
| homepage | string |  |
| summary | string |  |
| logo_path | string |  |
| directory_path | string |  |
| version | string |  |
| changelog | string |  |
| callback | string |  |

**Example:**

    void onModAdded(int result, modworks::Mod* mod)
    {
      if(result == 200)
      {
        cout<<"Mod added with id: "<<mod->id<<endl;
      }
    }

    [...]

    mworks->addMod( "test22",
                  "http://hello.com",
                  "test test test test test test test test test test test test test test test",
                  "logo.png",
                  "dir/moddir",
                  "0.0.1",
                  "This is a changelog text",
                  &onModAdded);