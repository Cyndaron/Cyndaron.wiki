| Endpoint | Method | Extra variables (if applicable) | 
|----------|--------|---------------------------------|
| `/category/<id>` | GET | |
| `/category/add` | POST | `name`
| `/category/addtomenu` | POST | |
| `/category/delete/<id>` | POST |
| `/category/edit/<id>` | POST | `name`
| `/photoalbum/<id>` | GET | |
| `/photoalbum/add` | POST | `name`
| `/photoalbum/addtomenu` | POST | |
| `/photoalbum/delete/<id>` | POST |
| `/photoalbum/edit/<id>` | POST | `name`
| `/sub/<id>` | GET | |
| `/sub/add` | POST | `name`
| `/sub/addtomenu` | POST | |
| `/sub/delete/<id>` | POST |
| `/sub/edit/<id>` | POST | `name`
| `/user/add` | POST | `username`, `email`, `level`; `password` (optional)
| `/user/delete/<id>` | POST |
| `/user/edit/<id>` | POST | `username`, `email`, `level`
| `/user/resetpassword/<id>` | POST |