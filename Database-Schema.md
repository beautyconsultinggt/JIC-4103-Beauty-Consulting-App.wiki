![JIC4103-MongoDB drawio](https://github.com/user-attachments/assets/517e943e-4824-4b12-b71b-b03193e43edd)

There are 4 collections: Accounts, Appointments, Chats, Photos. Each document in any collection, by defaults in Mongoose, has an _id field that acts as a primary key. 

## Accounts
This collection stores account data for authentication and profiles. All the data for a single user is stored in a single document. There are two kinds of documents that can be stored in Accounts: clients and stylists. Since their schemas share some, but not all fields, we use Mongoose.discriminator to implement polymorphism. 

Specifically, shared fields for authentication are defined in models/account.js
The fields that differ are defined in models/client.js and models/stylist.js

The inheritance/polymorphism is achieved with the line below, which basically says that Client (which is a mongoose.Model) contains the union of the fields in Account and ClientSchema.
```
const Client = Account.discriminator("Client", ClientSchema);
```

## Photos
Each document in this collection is a user-uploaded photo. The fields in each document are
- data: a binary buffer containing the photo's raw data
- contentType: image encoding format
- uploadDate: self-explanatory

## Appointments
> TODO:
## Chats
>TODO:

