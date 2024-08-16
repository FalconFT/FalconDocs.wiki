## Unknown operation code message

Sometimes in Consolidations Module it's not possible to map new operation types provided by the provider. By default, FALCON doesn't allow to map operation types that are not defined *and nobody knows why the hell it's not allowed* :/

![image](https://github.com/user-attachments/assets/bbb2cab1-53be-4553-86cf-e0ef911c17e5)

### Fixing the issue

The Falcon user has to add the new operation code in the table consolidations.AssignmentsFixed in database Falcon. If the user cannot address this, we should to connect to the server and add the record manually, specifying the ProviderId (3 for Andbank for example) and the new provider operation code.

> Note: This may be addressed in the future, allowing the end user to add these new codes to the table if doesn't exists yet.