To install using the composer, run the following command on your console :

`
composer require alirezax5/mime-type
`

***

Get the mime_type by file extension :

`MimeType::getMimeFromExtension(string $extension)`

| Input  | type | dec |
| ------------- | ------------- | ------------- |
| extension  | string  | This entry must be a file extension

| return | dec |
| ------------- | ------------- |
| string or bool | Returns the file type based on the extension and returns false if it is not in the list

***

Get the extension  by mime_type :

`MimeType::getExtensionFromMimeType(string $Mime_Type)`


| Input  | type | dec |
| ------------- | ------------- | ------------- |
| Mime_Type| string  | The input must be mime_type

| return | dec |
| ------------- | ------------- |
| string or bool | Returns the file extension based on mime_type

***

Get the Mime_Type by FileName :

`MimeType::getMimeFromFileName(string $filename)`


| Input  | type | dec |
| ------------- | ------------- | ------------- |
| filename| string  | The input must be a file name

| return | dec |
| ------------- | ------------- |
| string or bool | Returns the mime_type based on the filename


***
Get the extension by FileName :

`MimeType::getExtensionFromFileName(string $filename)`


| Input  | type | dec |
| ------------- | ------------- | ------------- |
| filename| string  | The input must be a file name

| return | dec |
| ------------- | ------------- |
| string or bool | Returns the extension based on the filename

***
Get the extension by file content:

`MimeType::getExtensionFromContent(string $path )`


| Input  | type | dec |
| ------------- | ------------- | ------------- |
| path | string  | The input must be the path to a real file

| return | dec |
| ------------- | ------------- |
| string or bool | Returns the extension based on the file content


***

***
Get the mime_type by file content:

`MimeType::getMimeFromContent(string $path )`


| Input  | type | dec |
| ------------- | ------------- | ------------- |
| path | string  | The input must be the path to a real file

| return | dec |
| ------------- | ------------- |
| string or bool | Returns the mime_type based on the file content


Registration of authoized extensions for file validation :

`MimeType::setAllowExtension(...$Extension)`


| Input  | type | dec |
| ------------- | ------------- | ------------- |
| Extension| array or multi string |  This entry must be a file extension

| return | dec |
| ------------- | ------------- |
| MimeType | ...


***

Registration of authoized mime_type for file validation :

`MimeType::setAllowMime(...$mime_type)`


| Input  | type | dec |
| ------------- | ------------- | ------------- |
| mime_type| array or multi string |  This entry must be a file mime_type

| return | dec |
| ------------- | ------------- |
| MimeType | ...


***

file Validation by extension :
`MimeType::isAllowExtension(string $filename)`

| Input  | type | dec |
| ------------- | ------------- | ------------- |
| filename| string  | The input must be a file name

| return | dec |
| ------------- | ------------- |
|  bool | If the file is allowed, it returns true, otherwise false


***

file Validation by mime_type:
`MimeType::isAllowMime(string $filename)`

| Input  | type | dec |
| ------------- | ------------- | ------------- |
| filename| string  | The input must be a file name

| return | dec |
| ------------- | ------------- |
|  bool | If the file is allowed, it returns true, otherwise false


***

File Validation  by two previos items:

`MimeType::isAllowed(string $filename)`

| Input  | type | dec |
| ------------- | ------------- | ------------- |
| filename| string  | The input must be a file name

| return | dec |
| ------------- | ------------- |
|  bool | If the file is allowed, it returns true, otherwise false

