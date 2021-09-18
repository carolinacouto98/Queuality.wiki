## Módulo de Secções
## GET /sections
Pedido
Headers: content-type: application/json

Resposta

Status Code: 200

Headers: content-type: application/json


Body: 

{

    "title": "Get Sections",
    "class": [ "Sections" ],
    "links": [
        {
            "rel": [ "self" ],
            "href": "/queuality/api/sections"
        }
    ],
    "entities": [
        {
            "rel": [ "/rel/section" ],
            "properties": {
                "_id": "Section 1",
                "employees": [],
                "queue": [
                    "B4",
                    "B5",
                    "B6",
                    "B7",
                    "A4",
                    "A5",
                    "F3"
                ],
                "subjects": [
                    {
                        "name": "A",
                        "priority": false,
                        "description": "Finanças",
                        "desks": [
                            "desk1",
                            "desk2"
                        ],
                        "date": "2021-08-24T10:35:11.703Z",
                        "currentTicket": 1,
                        "totalTickets": 5,
                        "callingDesk": "desk 1"
                    },
                    {
                        "name": "B",
                        "priority": true,
                        "description": "Prioritário",
                        "desks": [],
                        "currentTicket": 3,
                        "totalTickets": 7,
                        "date": "2021-08-24T11:10:28.094Z",
                        "callingDesk": "desk 1"
                    },
                    {
                        "name": "F",
                        "priority": false,
                        "description": "Some",
                        "desks": [],
                        "currentTicket": 2,
                        "totalTickets": 3,
                        "callingDesk": "desk 1",
                        "date": null
                    }
                ],
                "workingHours": {
                    "begin": "10:0",
                    "end": "20:0",
                    "duration": 30
                }
            },
            "links": [
                {
                    "rel": [ "self" ],
                    "href": "/queuality/api/sections/Section 1"
                },
                {
                    "rel": [ "/rel/subjects" ],
                    "href": "/queuality/api/sections/Section 1/subjects"
                },
                {
                    "rel": ["/rel/queue"],
                    "href": "/queuality/api/sections/Section 1/queue"
                }
            ],
            "class": [ "Section" ],
            "actions": [
                {
                    "name": "update-section",
                    "title": "Update a Section",
                    "method": "PATCH",
                    "href": "/queuality/api/sections/Section 1",
                    "type": "application/vnd.siren+json",
                    "fields": [
                        {
                            "name": "working-hours",
                            "type": "object"
                        }
                    ]
                },
                {
                    "name": "delete-section",
                    "title": "Delete a Section",
                    "method": "DELETE",
                    "href": "/queuality/api/sections/Section 1",
                    "type": "application/vnd.siren+json"
                }
            ],
            "title": "Get Section"
        },
        {
            "rel": [ "/rel/section" ],
            "properties": {
                "_id": "Section 2",
                "employees": [],
                "queue": [
                    "A7",
                    "A6",
                    "A5",
                    "A4",
                    "A3",
                    "A2",
                    "B3"
                ],
                "subjects": [
                    {
                        "name": "A",
                        "priority": true,
                        "description": "Prioritário",
                        "desks": [],
                        "currentTicket": 0,
                        "totalTickets": 7,
                        "date": "2021-06-29T16:01:36.710Z"
                    },
                    {
                        "name": "B",
                        "priority": false,
                        "description": "Something",
                        "desks": null,
                        "currentTicket": 0,
                        "totalTickets": 0,
                        "date": "2021-08-11T11:13:08.635Z"
                    },
                    {
                        "name": "C",
                        "priority": false,
                        "description": "Something",
                        "desks": null,
                        "currentTicket": 0,
                        "totalTickets": 0,
                        "date": "2021-08-11T11:13:08.635Z"
                    },
                    {
                        "name": "D",
                        "priority": false,
                        "description": "Something",
                        "desks": null,
                        "currentTicket": 0,
                        "totalTickets": 0,
                        "date": "2021-08-11T11:17:54.824Z"
                    },
                    {
                        "name": "E",
                        "priority": false,
                        "description": "Some",
                        "desks": null,
                        "currentTicket": 0,
                        "totalTickets": 0,
                        "date": "2021-08-11T11:17:54.824Z"
                    },
                    {
                        "name": "F",
                        "priority": false,
                        "description": "Some",
                        "desks": null,
                        "currentTicket": 0,
                        "totalTickets": 0,
                        "date": "2021-08-11T11:17:54.824Z"
                    }
                ],
                "workingHours": {
                    "begin": "10:0",
                    "end": "20:0",
                    "duration": 30
                }
            },
            "links": [
                {
                    "rel": [ "self" ],
                    "href": "/queuality/api/sections/Section 2"
                },
                {
                    "rel": [ "/rel/subjects" ],
                    "href": "/queuality/api/sections/Section 2/subjects"
                },
                {
                    "rel": [ "/rel/queue" ],
                    "href": "/queuality/api/sections/Section 2/queue"
                }
            ],
            "class": [ "Section" ],
            "actions": [
                {
                    "name": "update-section",
                    "title": "Update a Section",
                    "method": "PATCH",
                    "href": "/queuality/api/sections/Section 2",
                    "type": "application/vnd.siren+json",
                    "fields": [
                        {
                            "name": "working-hours",
                            "type": "object"
                        }
                    ]
                },
                {
                    "name": "delete-section",
                    "title": "Delete a Section",
                    "method": "DELETE",
                    "href": "/queuality/api/sections/Section 2",
                    "type": "application/vnd.siren+json"
                }
            ],
            "title": "Get Section"
        },
        {
            "rel": [ "/rel/section" ],
            "properties": {
                "_id": "Section 3",
                "employees": [],
                "queue": [],
                "subjects": [],
                "workingHours": {
                    "begin": "10:0",
                    "end": "20:0",
                    "duration": 30
                }
            },
            "links": [
                {
                    "rel": [ "self" ],
                    "href": "/queuality/api/sections/Section 3"
                },
                {
                    "rel": [ "/rel/subjects" ],
                    "href": "/queuality/api/sections/Section 3/subjects"
                },
                {
                    "rel": [ "/rel/queue" ],
                    "href": "/queuality/api/sections/Section 3/queue"
                }
            ],
            "class": [ "Section" ],
            "actions": [
                {
                    "name": "update-section",
                    "title": "Update a Section",
                    "method": "PATCH",
                    "href": "/queuality/api/sections/Section 3",
                    "type": "application/vnd.siren+json",
                    "fields": [
                        {
                            "name": "working-hours",
                            "type": "object"
                        }
                    ]
                },
                {
                    "name": "delete-section",
                    "title": "Delete a Section",
                    "method": "DELETE",
                    "href": "/queuality/api/sections/Section 3",
                    "type": "application/vnd.siren+json"
                }
            ],
            "title": "Get Section"
        },
        {
            "rel": [ "/rel/section" ],
            "properties": {
                "_id": "Section 4",
                "employees": [],
                "queue": [],
                "subjects": [],
                "workingHours": {
                    "begin": "10:0",
                    "end": "20:0",
                    "duration": 30
                }
            },
            "links": [
                {
                    "rel": [ "self" ],
                    "href": "/queuality/api/sections/Section 4"
                },
                {
                    "rel": [ "/rel/subjects" ],
                    "href": "/queuality/api/sections/Section 4/subjects"
                },
                {
                    "rel": [ "/rel/queue" ],
                    "href": "/queuality/api/sections/Section 4/queue"
                }
            ],
            "class": [ "Section" ],
            "actions": [
                {
                    "name": "update-section",
                    "title": "Update a Section",
                    "method": "PATCH",
                    "href": "/queuality/api/sections/Section 4",
                    "type": "application/vnd.siren+json",
                    "fields": [
                        {
                            "name": "working-hours",
                            "type": "object"
                        }
                    ]
                },
                {
                    "name": "delete-section",
                    "title": "Delete a Section",
                    "method": "DELETE",
                    "href": "/queuality/api/sections/Section 4",
                    "type": "application/vnd.siren+json"
                }
            ],
            "title": "Get Section"
        },
        {
            "rel": [ "/rel/section" ],
            "properties": {
                "_id": "Section 5",
                "employees": [],
                "queue": [],
                "subjects": [],
                "workingHours": {
                    "begin": "9:30",
                    "end": "20:0",
                    "duration": 30
                }
            },
            "links": [
                {
                    "rel": [ "self" ],
                    "href": "/queuality/api/sections/Section 5"
                },
                {
                    "rel": [ "/rel/subjects" ],
                    "href": "/queuality/api/sections/Section 5/subjects"
                },
                {
                    "rel": [ "/rel/queue" ],
                    "href": "/queuality/api/sections/Section 5/queue"
                }
            ],
            "class": [ "Section" ],
            "actions": [
                {
                    "name": "update-section",
                    "title": "Update a Section",
                    "method": "PATCH",
                    "href": "/queuality/api/sections/Section 5",
                    "type": "application/vnd.siren+json",
                    "fields": [
                        {
                            "name": "working-hours",
                            "type": "object"
                        }
                    ]
                },
                {
                    "name": "delete-section",
                    "title": "Delete a Section",
                    "method": "DELETE",
                    "href": "/queuality/api/sections/Section 5",
                    "type": "application/vnd.siren+json"
                }
            ],
            "title": "Get Section"
        }
    ],
    "actions": [
        {
            "name": "add-section",
            "title": "Add a Section",
            "method": "POST",
            "href": "/queuality/api/sections",
            "type": "application/vnd.siren+json",
            "fields": [
                {
                    "name": "name",
                    "type": "text"
                },
                {
                    "name": "working-hours",
                    "type": "object"
                }
            ]
        }
    ]
}


## POST /sections

**Pedido**

Headers: content-type: application/json

Body:

{

    "_id": Identificador da nova secção,
    "workingHours": {
        "begin": "09:00:00",
        "end": "19:00:00",
        "duration": 30
    }
}

**Respostas**

Status Code : 201

Headers : content-type: application/json

Body:

 {

    "title": "Add a Section",
    "class": [ "Section" ],
    "properties": {
        "_id": "Section 6",
        "employees": [],
        "queue": [],
        "subjects": [],
        "workingHours": {
            "begin": "9:0",
            "end": "19:0",
            "duration": 30
        }
    },
    "links": [
        {
            "rel": [ "self" ],
            "href": "/queuality/api/sections"
        },
        {
            "rel": [ "/rel/section" ],
            "href": "/queuality/api/sections/Section 6"
        }
    ]
}

Status Code: 409

Headers: content-type: application/json

Body: 

{

    "error": {
        "name": "ALREADY_EXISTS",
        "status": 409,
        "message": "The given section is already in the database"
    }
}

Status Code: 400

Headers: content-type: application/json

Body: 

{

    "error": {
        "name": "BAD_REQUEST",
        "status": 400,
        "message": "Missing Required Parameters"
    }
}

## GET /sections/:sectionId

**Pedido**

Headers: content-type: application/json

Path Parameter : sectionId - o identificador da secção

**Respostas**

Status Code: 200

Headers: content-type: application/json

Body: 

{

    "title": "Get Section",
    "class": [ "Section" ],
    "properties": {
        "_id": "Section 1",
        "employees": [],
        "queue": [
            "B4",
            "B5",
            "B6",
            "B7",
            "A4",
            "A5",
            "F3"
        ],
        "subjects": [
            {
                "name": "A",
                "priority": false,
                "description": "Finanças",
                "desks": [
                    "desk1",
                    "desk2"
                ],
                "date": "2021-08-24T10:35:11.703Z",
                "currentTicket": 1,
                "totalTickets": 5,
                "callingDesk": "desk 1"
            },
            {
                "name": "B",
                "priority": true,
                "description": "Prioritário",
                "desks": [],
                "currentTicket": 3,
                "totalTickets": 7,
                "date": "2021-08-24T11:10:28.094Z",
                "callingDesk": "desk 1"
            },
            {
                "name": "F",
                "priority": false,
                "description": "Some",
                "desks": [],
                "currentTicket": 2,
                "totalTickets": 3,
                "callingDesk": "desk 1",
                "date": null
            }
        ],
        "workingHours": {
            "begin": "10:0",
            "end": "20:0",
            "duration": 30
        }
    },
    "links": [
        {
            "rel": [ "self" ],
            "href": "/queuality/api/sections"
        },
        {
            "rel": [ "/rel/section" ],
            "href": "/queuality/api/sections/Section 1"
        }
    ],
    "actions": [
        {
            "name": "update-section",
            "title": "Update a Section",
            "method": "PATCH",
            "href": "/queuality/api/sections/Section 1",
            "type": "application/vnd.siren+json",
            "fields": [
                {
                    "name": "working-hours",
                    "type": "object"
                }
            ]
        },
        {
            "name": "answer-ticket",
            "title": "Answer a Ticket",
            "method": "GET",
            "href": "/queuality/api/sections/Section 1/queue",
            "type": "application/vnd.siren+json"
        }
    ]
}

Status Code: 404

Headers: content-type: application/json

Body: 

{

    "error": {
        "name": "NOT_FOUND",
        "status": 404,
        "message": "The section Section 6 is not in the database"
    }
} 
   
## PATCH /sections/:sectionId

**Pedido**

Headers: content-type: application/json

Path Parameter : sectionId - o identificador da secção

Body:

{

    "workingHours": {
        "begin" : "09:30",
        "end": "20:00",
        "duration": 30
    }
}

**Respostas**

Status Code: 200

Headers: content-type: application/json

Body:

{

    "title": "Update a Section",
    "class": [
        {
            "rel": [ "self" ],
            "href": "/queuality/api/sections/Section 1"
        },
        {
            "rel": [ "/rel/sections" ],
            "href": "/queuality/api/sections"
        }
    ],
    "links": {
        "_id": "Section 1",
        "employees": [],
        "queue": [
            "B4",
            "B5",
            "B6",
            "B7",
            "A4",
            "A5",
            "F3"
        ],
        "subjects": [
            {
                "name": "A",
                "priority": false,
                "description": "Finanças",
                "desks": [
                    "desk1",
                    "desk2"
                ],
                "date": "2021-08-24T10:35:11.703Z",
                "currentTicket": 1,
                "totalTickets": 5,
                "callingDesk": "desk 1"
            },
            {
                "name": "B",
                "priority": true,
                "description": "Prioritário",
                "desks": [],
                "currentTicket": 3,
                "totalTickets": 7,
                "date": "2021-08-24T11:10:28.094Z",
                "callingDesk": "desk 1"
            },
            {
                "name": "F",
                "priority": false,
                "description": "Some",
                "desks": [],
                "currentTicket": 2,
                "totalTickets": 3,
                "callingDesk": "desk 1",
                "date": null
            }
        ],
        "workingHours": {
            "begin": "9:30",
            "end": "20:0",
            "duration": 30
        }
    }
}

Status Code: 400

Headers: content-type: application/json

Body:


{

    "error": {
        "name": "BAD_REQUEST",
        "status": 400,
        "message": "Missing Parameters"
    }
}

Status Code: 404

Headers: content-type: application/json

Body:

{

    "error": {
        "name": "NOT_FOUND",
        "status": 404,
        "message": "The section Section 6 is not in the database"
    }
}


## DELETE /sections/:sectionId

**Pedido**

Headers : content-type: application/json 

Path Parameter : sectionId - o identificador da secção

**Respostas**

Status Code : 200 

Headers : content-type: application/json

Body: 

{

    "title": "Delete a Section",
    "links": [
        {
            "rel": [ "/rel/sections" ],
            "href": "/queuality/api/sections"
        }
    ]
}

Status Code: 404

Headers: content-type: application/json

Body:

{

    "error": {
        "name": "NOT_FOUND",
        "status": 404,
        "message": "The section Section 6 is not in the database"
    }
}


## GET /sections/:sectionId/queue

**Pedido**

Headers: content-type: application/json

Path Parameter : sectionId - o identificador da secção

**Respostas**

Status Code: 200       
                                                  
Headers: content-type: application/json

Body :

 {

    "title": "Get Tickets",
    "class": [ "Tickets" ],
    "properties": [
        "B4",
        "B5",
        "B6",
        "B7",
        "A4",
        "A5",
        "F3"
    ],
    "links": [
        {
            "rel": [ "self" ],
            "href": "/queuality/api/sections/Section 1/queue"
        }
    ]
}

Status Code: 404

Headers: content-type: application/json

Body:

{

    "error": {
        "name": "NOT_FOUND",
        "status": 404,
        "message": "The section Section 6 is not in the database"
    }
}

## GET /sections/:sectionId/queue?next\&subject=:subjectName\&desk=:deskId

**Pedido**

Headers: content-type: application/json

Path Parameter : sectionId - o identificador da secção

Query Parameters : subjectName - o identificador do assunto a ser chamado
deskId - o identificador do balcão a chamar a senha

**Respostas**

Status Code: 200
                                                      
Headers: content-type: application/json

Body:

{

    "title": "Next Ticket",
    "class": [ "Tickets" ],
    "properties": "B4",
    "links": [
        {
            "rel": [ "self" ],
            "href": "/queuality/api/sections/Section 1/queue?next&subject=B
            &desk=desk 1"
        }
    ]
}

Status Code: 404

Headers: content-type: application/json

Body:

{

    "error": {
        "name": "NOT_FOUND",
        "status": 404,
        "message": "The section Section 6 is not in the database"
    }
}

Status Code: 404

Headers: content-type: application/json

Body:

{

    "error": {
        "name": "NOT_FOUND",
        "status": 404,
        "message": "The section Subject G does not exists"
    }
}

## POST /sections/:sectionId/queue

**Pedido**

Headers: content-type: application/json

Path Parameter : sectionId - o identificador da secção

Body:

{

    "subject": Nome do assunto
}

**Respostas**

Status Code: 200
                                                        
Headers: content-type: application/json

Body :


{

    "title": "Add a Ticket",
    "class": [ "Tickets" ],
    "properties": 6,
    "links": [
        {
            "rel": [ "self" ],
            "href": "/queuality/api/sections/Section 1/queue"
        },
        {
            "rel": [ "/rel/section" ],
            "href": "/queuality/api/sections/Section 1"
        }
    ]
}

Status Code: 404

Headers: content-type: application/json

Body:


{

    "error": {
        "name": "NOT_FOUND",
        "status": 404,
        "message": "The section Section 6 is not in the database"
    }
}

Status Code: 404

Headers: content-type: application/json

Body:

{

    "error": {
        "name": "NOT_FOUND",
        "status": 404,
        "message": "The subject G does not exist"
    }
}

## GET /sections/:sectionId/subjects

**Pedido**

Headers: content-type: application/json

Path Parameter : sectionId - o identificador da secção

**Respostas**

Status Code: 200
                        
Headers: content-type: application/json

Body: 

{

    "title": "Get Subjects",
    "class": [ "Subjects" ],
    "properties": "Section 1",
    "links": [
        {
            "rel": [ "self" ],
            "href": "/queuality/api/sections/Section 1/subjects"
        }
    ],
    "entities": [
        {
            "rel": [ "/rel/subject" ],
            "properties": {
                "name": "A",
                "priority": false,
                "description": "Finanças",
                "desks": [
                    "desk1",
                    "desk2"
                ],
                "date": "2021-08-24T10:35:11.703Z",
                "currentTicket": 1,
                "totalTickets": 6,
                "callingDesk": "desk 1"
            },
            "links": [
                {
                    "rel": [ "self" ],
                    "href": "/queuality/api/sections/Section 1/subjects/A"
                }
            ],
            "class": [ "Subject" ],
            "actions": [
                {
                    "name": "update-subject",
                    "title": "Update a Subject",
                    "method": "PATCH",
                    "href": "/queuality/api/sections/Section 1/subjects/A",
                    "type": "application/vnd.siren+json",
                    "fields": [
                        {
                            "name": "priority",
                            "type": "boolean"
                        },
                        {
                            "name": "subject",
                            "type": "text"
                        },
                        {
                            "name": "desks",
                            "type": "object"
                        }
                    ]
                },
                {
                    "name": "delete-subject",
                    "title": "Delete a subject",
                    "method": "DELETE",
                    "href": "/queuality/api/sections/Section 1/subjects/A",
                    "type": "application/vnd.siren+json"
                },
                {
                    "name": "remove-ticket",
                    "title": "Remove a Ticket",
                    "method": "PUT",
                    "href": "/queuality/api/sections/Section 1/subjects/A",
                    "type": "application/vnd.siren+json",
                    "fields": [
                        {
                            "name": "ticket",
                            "type": "string"
                        }
                    ]
                }
            ],
            "title": "Get Subject"
        },
        {
            "rel": [ "/rel/subject" ],
            "properties": {
                "name": "B",
                "priority": true,
                "description": "Prioritário",
                "desks": [],
                "currentTicket": 3,
                "totalTickets": 7,
                "date": "2021-08-24T11:10:28.094Z",
                "callingDesk": "desk 1"
            },
            "links": [
                {
                    "rel": [ "self" ],
                    "href": "/queuality/api/sections/Section 1/subjects/B"
                }
            ],
            "class": [ "Subject" ],
            "actions": [
                {
                    "name": "update-subject",
                    "title": "Update a Subject",
                    "method": "PATCH",
                    "href": "/queuality/api/sections/Section 1/subjects/B",
                    "type": "application/vnd.siren+json",
                    "fields": [
                        {
                            "name": "priority",
                            "type": "boolean"
                        },
                        {
                            "name": "subject",
                            "type": "text"
                        },
                        {
                            "name": "desks",
                            "type": "object"
                        }
                    ]
                },
                {
                    "name": "delete-subject",
                    "title": "Delete a subject",
                    "method": "DELETE",
                    "href": "/queuality/api/sections/Section 1/subjects/B",
                    "type": "application/vnd.siren+json"
                },
                {
                    "name": "remove-ticket",
                    "title": "Remove a Ticket",
                    "method": "PUT",
                    "href": "/queuality/api/sections/Section 1/subjects/B",
                    "type": "application/vnd.siren+json",
                    "fields": [
                        {
                            "name": "ticket",
                            "type": "string"
                        }
                    ]
                }
            ],
            "title": "Get Subject"
        },
        {
            "rel": [ "/rel/subject" ],
            "properties": {
                "name": "F",
                "priority": false,
                "description": "Some",
                "desks": [],
                "currentTicket": 2,
                "totalTickets": 3,
                "callingDesk": "desk 1",
                "date": null
            },
            "links": [
                {
                    "rel": [ "self" ],
                    "href": "/queuality/api/sections/Section 1/subjects/F"
                }
            ],
            "class": [ "Subject" ],
            "actions": [
                {
                    "name": "update-subject",
                    "title": "Update a Subject",
                    "method": "PATCH",
                    "href": "/queuality/api/sections/Section 1/subjects/F",
                    "type": "application/vnd.siren+json",
                    "fields": [
                        {
                            "name": "priority",
                            "type": "boolean"
                        },
                        {
                            "name": "subject",
                            "type": "text"
                        },
                        {
                            "name": "desks",
                            "type": "object"
                        }
                    ]
                },
                {
                    "name": "delete-subject",
                    "title": "Delete a subject",
                    "method": "DELETE",
                    "href": "/queuality/api/sections/Section 1/subjects/F",
                    "type": "application/vnd.siren+json"
                },
                {
                    "name": "remove-ticket",
                    "title": "Remove a Ticket",
                    "method": "PUT",
                    "href": "/queuality/api/sections/Section 1/subjects/F",
                    "type": "application/vnd.siren+json",
                    "fields": [
                        {
                            "name": "ticket",
                            "type": "string"
                        }
                    ]
                }
            ],
            "title": "Get Subject"
        }
    ],
    "actions": [
        {
            "name": "add-subject",
            "title": "Add a Subject",
            "method": "POST",
            "href": "/queuality/api/sections/Section 1/subjects",
            "type": "application/vnd.siren+json",
            "fields": [
                {
                    "name": "name",
                    "type": "text"
                },
                {
                    "name": "priority",
                    "type": "boolean"
                },
                {
                    "name": "subject",
                    "type": "text"
                }
            ]
        }
    ]
}

Status Code: 404

Headers: content-type: application/json

Body:

{

    "error": {
        "name": "NOT_FOUND",
        "status": 404,
        "message": "The section Section 6 is not in the database"
    }
}

## POST /sections/:sectionId/subjects

**Pedido**

Headers: content-type: application/json

Path Parameter : sectionId - o identificador da secção

Body:

{

    "name": Nome do assunto,
    "priority": false,
    "description": "CC"
}

**Respostas**
Status Code: 200

Headers: content-type: application/json

Body: 

{

    "title": "Add a Subject",
    "class": [ "Subject" ],
    "properties": {
        "name": "A",
        "priority": false,
        "description": "CC",
        "desks": [],
        "currentTicket": 0,
        "totalTickets": 0,
        "callingDesk": ""
    },
    "links": [
        {
            "rel": [ "self" ],
            "href": "/queuality/api/sections/Section 3/subjects"
        },
        {
            "rel": [ "/rel/subject" ],
            "href": "/queuality/api/sections/Section 3/subjects/A"
        },
        {
            "rel": [ "/rel/sections" ],
            "href": "/queuality/api/sections"
        }
    ]
}

Status Code: 404

Headers: content-type: application/json

Body:

{

    "error": {
        "name": "NOT_FOUND",
        "status": 404,
        "message": "The section Section 6 is not in the database"
    }
}

Status Code: 409

Headers: content-type: application/json

Body:

{

    "error": {
        "name": "ALREADY_EXISTS",
        "status": 409,
        "message": "The subject A is already in the database"
    }
}

Status Code: 400

Headers: content-type: application/json

Body:

{

    "error": {
        "name": "BAD_REQUEST",
        "status": 400,
        "message": "Missing Required Parameters"
    }
}

## PATCH /sections/:sectionId/subjects/:subjectName

**Pedido**

 Headers: content-type: application/json

 Path Parameter : sectionId - o identificador da secção

subjectName - o identificador do assunto

Body:

{

   "desks": ["desk1", "desk2"]   
}    

 
**Respostas**

Status Code: 200

Headers: content-type: application/json

Body: 

{

    "title": "Update a Subject",
    "class": [ "Subject" ],
    "properties": {
        "name": "A",
        "priority": false,
        "description": null,
        "desks": [
            "desk1",
            "desk2"
        ],
        "subject": "Finanças",
        "date": "2021-08-24T10:35:11.703Z",
        "currentTicket": 1,
        "totalTickets": 6
    },
    "links": [
        {
            "rel": [ "self" ],
            "href": "/queuality/api/sections/Section 1/subjects/A"
        },
        {
            "rel": [ "/rel/subjects" ],
            "href": "/queuality/api/sections/Section 1/subjects"
        }
    ]
}

Status Code: 404

Headers: content-type: application/json

Body:

{

    "error": {
        "name": "NOT_FOUND",
        "status": 404,
        "message": "The section Section 6 is not in the database"
    }
}

Status Code: 404

Headers: content-type: application/json

Body:

{

    "error": {
        "name": "NOT_FOUND",
        "status": 404,
        "message": "The section Subject G does not exists"
    }
}

Status Code: 400

Headers: content-type: application/json

Body:

{

    "error": {
        "name": "BAD_REQUEST",
        "status": 400,
        "message": "Missing Required Parameters"
    }
}

## PUT /sections/:sectionId/subjects/:subjectName

**Pedido**

Headers: content-type: application/json

Path Parameter : sectionId - o identificador da secção

subjectName - o identificador do assunto

Body:

{

    "ticket": Bilhete a ser removido
}
    
**Respostas**

Status Code: 200

Headers: content-type: application/json

Body : 

{

    "title": "Remove a Ticket",
    "class": [ "Ticket" ],
    "properties": "A5",
    "links": [
        {
            "rel": [ "self" ],
            "href": "/queuality/api/sections/Section 2/subjects/A"
        }
    ]
}

Status Code: 404

Headers: content-type: application/json

Body:

{

    "error": {
        "name": "NOT_FOUND",
        "status": 404,
        "message": "The section Section 6 is not in the database"
    }
}

Status Code: 404

Headers: content-type: application/json

Body:

{

    "error": {
        "name": "NOT_FOUND",
        "status": 404,
        "message": "The section Subject G does not exists"
    }
}

Status Code: 404

Headers: content-type: application/json

Body:

{

    "error": {
        "name": "NOT_FOUND",
        "status": 404,
        "message": "The ticket A20 does not exists in Section 2"
    }
}

## DELETE /sections/:sectionId/subjects/:subjectName

**Pedido**

Headers: content-type: application/json

Path Parameter : sectionId - o identificador da secção

subjectName - o identificador do assunto

**Respostas**

Status Code: 200

Headers: content-type: application/json

Body : 

{

    "title": "Delete a Subject",
    "class": [ "Subject" ],
    "links": [
        {
            "rel": [ "/rel/subjects" ],
            "href": "/queuality/api/sections/Section 2/subjects"
        }
    ]
}

Status Code: 404

Headers: content-type: application/json

Body:

{

    "error": {
        "name": "NOT_FOUND",
        "status": 404,
        "message": "The section Section 6 is not in the database"
    }
}

Status Code: 404

Headers: content-type: application/json

Body:

{

    "error": {
        "name": "NOT_FOUND",
        "status": 404,
        "message": "The section Subject G does not exists"
    }
}

## Módulo de Marcações

## GET sections/:sectionId/appointments?subject=:subjectName\&desk=:deskId

## Pedido

Headers: content-type: application/json

Path Parameter : sectionId - o identificador da secção

Query Parameters: subjectName - o identificador do assunto

deskId - o identificador do balcão

Respostas

Status Code: 200
 
Headers: content-type: application/json

Body : 

{

    "title": "Get Appointments",
    "class": [ "Appointments" ],
    "links": [
        {
            "rel": [ "self" ],
            "href": "/queuality/api/sections/Section 1/appointments?subject=Finanças
            &desk=Desk 1"
        }
    ],
    "entities": [],
    "actions": [
        {
            "name": "add-appointment",
            "title": "Add an Appointment",
            "method": "POST",
            "href": "/queuality/api/appointments",
            "type": "application/vnd.siren+json",
            "fields": [
                {
                    "name": "date",
                    "type": "datetime"
                },
                {
                    "name": "desk",
                    "type": "string"
                },
                {
                    "name": "subject",
                    "type": "string"
                },
                {
                    "name": "section",
                    "type": "string"
                }
            ]
        }
    ]
}

Status Code: 404

Headers: content-type: application/json

Body:

{

    "error": {
        "name": "NOT_FOUND",
        "status": 404,
        "message": "The section Section 6 is not in the database"
    }
}

## POST /sections/:sectionId/appointments

**Pedido**

Headers: content-type: application/json

Path Parameter : sectionId - o identificador da secção

Body:

{

    "date": "10/3/2021 19:00",
    "subject": Descrição do assunto
}

**Respostas**

Status Code: 200

Headers: content-type: application/json
 
Body : 

{

    "title": "Add an Appointment",
    "class": [ "Appointments" ],
    "properties": {
        "_id": "61446a176ce4ad0262434966",
        "date": "2021-10-03T18:00:00.000Z",
        "desk": "desk1",
        "section": "Section 1",
        "subject": "Finanças"
    }
}

Status Code: 404

Headers: content-type: application/json

Body:

{

    "error": {
        "name": "NOT_FOUND",
        "status": 404,
        "message": "The section Section 6 is not in the database"
    }
}

Status Code: 404

Headers: content-type: application/json

Body:

{

    "error": {
        "name": "NOT_FOUND",
        "status": 404,
        "message": "The subject CC does not exists"
    }
}

Status Code: 400

Headers: content-type: application/json

Body:

{

    "error": {
        "name": "BAD_REQUEST",
        "status": 400,
        "message": "Missing required Parameters"
    }
}

## GET /sections/:sectionId/appointments/:appointmentId

**Pedido**

Headers: content-type: application/json

Path Parameter : sectionId - o identificador da secção

appointmentId - o identificador da marcação

Resposta

Status Code: 200

Headers: content-type: application/json

Body : 

{

    "title": "Get an Appointment",
    "class": [ "Appointment" ],
    "properties": {
        "_id": "61446a176ce4ad0262434966",
        "date": "2021-10-03T19:00:00.000Z",
        "desk": "desk1",
        "section": "Section 1",
        "subject": "Finanças"
    },
    "links": [
        {
            "rel": [ "self" ],
            "href": "/queuality/api/sections/Section 1/appointments/
            61446a176ce4ad0262434966"
        }
    ],
    "actions": [
        {
            "name": "delete-appointment",
            "title": "Delete an Appointment",
            "method": "DELETE",
            "href": "/queuality/api/appointments/61446a176ce4ad0262434966",
            "type": "application/vnd.siren+json"
        },
        {
            "name": "update-appointment",
            "title": "Update an Appointment",
            "method": "PATCH",
            "href": "/queuality/api/appointments/61446a176ce4ad0262434966",
            "type": "application/vnd.siren+json",
            "fields": [
                {
                    "name": "date",
                    "type": "datetime"
                }
            ]
        }
    ]
}

Status Code: 404

Headers: content-type: application/json
Body:

{

    "error": {
        "name": "NOT_FOUND",
        "status": 404,
        "message": "The section Section 6 is not in the database"
    }
}

Status Code: 404

Headers: content-type: application/json

Body:

{

    "error": {
        "name": "NOT_FOUND",
        "status": 404,
        "message": "The appointment with id 61446a176ce4ad0262434967 does not exist"
    }
}

## PATCH /appointments/:appointmentId

## Pedido

Headers: content-type: application/json

Path Parameter : appointmentId - o identificador da marcação

Body:

{

    "date": "10/6/2021 16:00"
}

**Respostas**

Status Code: 200

Headers: content-type: application/json

Body : 

{

    "title": "Update an Appointment",
    "class": [ "Appointment" ],
    "properties": {
        "_id": "61446a176ce4ad0262434966",
        "date": "2021-10-06T15:00:00.000Z",
        "desk": "desk1",
        "section": "Section 1",
        "subject": "Finanças"
    },
    "links": [
        {
            "rel": [ "self" ],
            "href": "/queuality/api/sections/Section 1/appointments/
            61446a176ce4ad0262434966"
        },
        {
            "rel": [ "/rel/appointments" ],
            "href":"/queuality/api/sections/Section 1/appointments?subject=Finanças
            &desk=desk1"
        } 
    ]
}

Status Code: 404

Headers: content-type: application/json

Body:

{

    "error": {
        "name": "NOT_FOUND",
        "status": 404,
        "message": "The appointment with id 61446a176ce4ad0262434967 does not exist"
    }
}

Status Code: 400

Headers: content-type: application/json

Body:

{

    "error": {
        "name": "BAD_REQUEST",
        "status": 400,
        "message": "Missing Parameters"
    }
}

## DELETE /appointments/:appointmentId

## Pedido

Headers: content-type: application/json

Path Parameter : appointmentId - o identificador da marcação


## Respostas

Status Code: 200

Headers: content-type: application/json

Body : 

{

    "title": "Delete an Appointment",
    "class": [ "Appointment" ],
    "links": [ 
        {
            "rel": [ "/rel/appointments" ],
            "href":"/queuality/api/sections/Section 1/appointments?subject=Finanças
            &desk=desk1"
        } 
    ]
}

Status Code: 404

Headers: content-type: application/json

Body:

{

    "error": {
        "name": "NOT_FOUND",
        "status": 404,
        "message": "The appointment with id 61446a176ce4ad0262434967 does not exist"
    }
}

## GET /sections/:sectionId/availableHours?subject=:subject\&day=:day


**Pedido**

Headers: content-type: application/json

Path Parameter : sectionId - o identificador da secção

Query Parameters: subject - o identificador do assunto

day - a data para que se pretende fazer esta pesquisa

**Respostas**

Status Code: 200
 
Headers: content-type: application/json

Body : 

{

    "title": "Get Available Hours",
    "class": [ "Appointment" ],
    "properties": [
        "9:30",
        "10:00",
        "10:30",
        "11:00",
        "11:30",
        "12:00",
        "12:30",
        "13:00",
        "13:30",
        "14:00",
        "14:30",
        "15:00",
        "15:30",
        "16:00",
        "16:30",
        "17:00",
        "17:30",
        "18:00",
        "18:30",
        "19:00",
        "19:30"
    ],
    "links": [ 
        {
            "rel": [ "self" ],
            "href": "/queuality/api/sections/Section 1/availableHours?
            subject=Finanças&day=10/2/2021"
        }
    ]
}

Status Code: 404

Headers: content-type: application/json

Body:

{

    "error": {
        "name": "NOT_FOUND",
        "status": 404,
        "message": "The section Section 6 is not in the database"
    }
}

Status Code: 404

Headers: content-type: application/json

Body:

{

    "error": {
        "name": "NOT_FOUND",
        "status": 404,
        "message": "The subject CC does not exists"
    }
}

Status Code: 400

Headers: content-type: application/json

Body:

{

    "error": {
        "name": "BAD_REQUEST",
        "status": 400,
        "message": "Invalid Query Parameters"
    }
}

## GET sections/:sectionId/nextAvailableDay?subject=:subject

**Pedido**
Headers: content-type: application/json

Path Parameter : sectionId - o identificador da secção

Query Parameters: subject - o identificador do assunto

**Resposta**

Status Code: 200

Headers: content-type: application/json

Body :

{

    "title": "Get Available Day",
    "class": [ "Appointment" ],
    "properties": "2021-09-17T11:08:34.421Z",
    "links": [
        {
            "rel": [ "self" ],
            "href": "/queuality/api/sections/Section 1/nextAvailableDay?
            subject=Finanças"
        }
    ]
}


Status Code: 404

Headers: content-type: application/json

Body:

{

    "error": {
        "name": "NOT_FOUND",
        "status": 404,
        "message": "The section Section 6 is not in the database"
    }
}

Status Code: 400

Headers: content-type: application/json

Body:

{

    "error": {
        "name": "BAD_REQUEST",
        "status": 400,
        "message": "Invalid Query Parameters"
    }
}

## Módulo de Funcionários

## GET /employees

**Pedido**

Headers: content-type: application/json

**Resposta**

Status Code: 200

Headers: content-type: application/json

Body: 

{

    "title": "Get Employees",
    "class": [ "Employees" ],
    "links": [
        {
            "rel": [ "self" ],
            "href": "/queuality/api/employees"
        }
    ],
    "entities": [
        {
            "rel": [ "/rel/employee" ],
            "properties": {
                "_id": "n.rafaelcardeal@hotmail.com",
                "name": "Nuno Rafael Cardeal",
                "roles": [
                    "Manage Sections",
                    "Manage Section",
                    "Manage Employees"
                ],
                "picture": "",
                "sections": [ "Imunologia" ]
            },
            "links": [
                {
                    "rel": [ "self" ],
                    "href": "/queuality/api/api/employes/n.rafaelcardeal@hotmail.com"
                }
            ],
            "class": [ "Employee" ],
            "actions": [
                {
                    "name": "update-employee",
                    "title": "Update an Employee",
                    "method": "PATCH",
                    "href": "/queuality/api/employees/n.rafaelcardeal@hotmail.com",
                    "type": "application/vnd.siren+json",
                    "fields": [
                        {
                            "name": "name",
                            "type": "string"
                        },
                        {
                            "name": "roles",
                            "type": "object"
                        },
                        {
                            "name": "sections",
                            "type": "object"
                        },
                        {
                            "name": "picture",
                            "type": "string"
                        }
                    ]
                },
                {
                    "name": "delete-employee",
                    "title": "Delete an Employee",
                    "method": "DELETE",
                    "href": "/queuality/api/employees/n.rafaelcardeal@hotmail.com",
                    "type": "application/vnd.siren+json"
                }
            ]
        },
        {
            "rel": [ "/rel/employee" ],
            "properties": {
                "_id": "n.rafaelcardeal@gmail.com",
                "name": "Nuno Rafael Cardeal",
                "roles": [
                    "Manage Sections",
                    "Manage Section",
                    "Manage Employees"
                ],
                "picture": "",
                "sections": [ "Imunologia" ]
            },
            "links": [
                {
                    "rel": [ "self" ],
                    "href": "/queuality/api/api/employes/n.rafaelcardeal@gmail.com"
                }
            ],
            "class": [ "Employee" ],
            "actions": [
                {
                    "name": "update-employee",
                    "title": "Update an Employee",
                    "method": "PATCH",
                    "href": "/queuality/api/employees/n.rafaelcardeal@gmail.com",
                    "type": "application/vnd.siren+json",
                    "fields": [
                        {
                            "name": "name",
                            "type": "string"
                        },
                        {
                            "name": "roles",
                            "type": "object"
                        },
                        {
                            "name": "sections",
                            "type": "object"
                        },
                        {
                            "name": "picture",
                            "type": "string"
                        }
                    ]
                },
                {
                    "name": "delete-employee",
                    "title": "Delete an Employee",
                    "method": "DELETE",
                    "href": "/queuality/api/employees/n.rafaelcardeal@gmail.com",
                    "type": "application/vnd.siren+json"
                }
            ]
        },
        {
            "rel": [ "/rel/employee" ],
            "properties": {
                "_id": "carolinacouto98@gmail.com",
                "picture": "",
                "name": "Carolina Couto",
                "roles": [],
                "sections": []
            },
            "links": [
                {
                    "rel": [ "self" ],
                    "href": "/queuality/api/api/employes/carolinacouto98@gmail.com"
                }
            ],
            "class": [ "Employee" ],
            "actions": [
                {
                    "name": "update-employee",
                    "title": "Update an Employee",
                    "method": "PATCH",
                    "href": "/queuality/api/employees/carolinacouto98@gmail.com",
                    "type": "application/vnd.siren+json",
                    "fields": [
                        {
                            "name": "name",
                            "type": "string"
                        },
                        {
                            "name": "roles",
                            "type": "object"
                        },
                        {
                            "name": "sections",
                            "type": "object"
                        },
                        {
                            "name": "picture",
                            "type": "string"
                        }
                    ]
                },
                {
                    "name": "delete-employee",
                    "title": "Delete an Employee",
                    "method": "DELETE",
                    "href": "/queuality/api/employees/carolinacouto98@gmail.com",
                    "type": "application/vnd.siren+json"
                }
            ]
        },
        {
            "rel": [ "/rel/employee" ],
            "properties": {
                "_id": "joana.campos.786@gmail.com",
                "name": "Joana Campos",
                "picture": "",
                "roles": [],
                "sections": []
            },
            "links": [
                {
                    "rel": [ "self" ],
                    "href": "/queuality/api/api/employes/joana.campos.786@gmail.com"
                }
            ],
            "class": [ "Employee" ],
            "actions": [
                {
                    "name": "update-employee",
                    "title": "Update an Employee",
                    "method": "PATCH",
                    "href": "/queuality/api/employees/joana.campos.786@gmail.com",
                    "type": "application/vnd.siren+json",
                    "fields": [
                        {
                            "name": "name",
                            "type": "string"
                        },
                        {
                            "name": "roles",
                            "type": "object"
                        },
                        {
                            "name": "sections",
                            "type": "object"
                        },
                        {
                            "name": "picture",
                            "type": "string"
                        }
                    ]
                },
                {
                    "name": "delete-employee",
                    "title": "Delete an Employee",
                    "method": "DELETE",
                    "href": "/queuality/api/employees/joana.campos.786@gmail.com",
                    "type": "application/vnd.siren+json"
                }
            ]
        }
    ],
    "actions": [
        {
            "name": "add-employee",
            "title": "Add a Employee",
            "method": "POST",
            "href": "/queuality/api/employees",
            "type": "application/vnd.siren+json",
            "fields": [
                {
                    "name": "name",
                    "type": "text"
                },
                {
                    "name": "roles",
                    "type": "object"
                },
                {
                    "name": "sections",
                    "type": "object"
                },
                {
                    "name": "picture",
                    "type": "string"
                }
            ]
        }
    ]
}

## POST /employees

**Pedido**

Headers: content-type: application/json

Body: 

{

    "_id": "joana.campos.786@gmail.com",
    "name": "Joana Campos"
}


**Resposta**

Status Code: 201

Headers: content-type: application/json

Body: 

{

    "title": "Add an Employee",
    "class": [ "Employee" ],
    "properties": {
        "_id": "joana.campos.786@gmail.com",
        "name": "Joana Campos",
        "picture": "",
        "roles": [],
        "sections": []
    },
    "links": [
        {
            "rel": [ "self" ],
            "href": "/queuality/api/employees"
        },
        {
            "rel": [ "/rel/employee" ],
            "href": "/queuality/api/employees/joana.campos.786@gmail.com"
        }
    ]
}

Status Code: 409

Headers: content-type: application/json

Body: 

{

    "error": {
        "name": "ALREADY_EXISTS",
        "status": 409,
        "message": "The given employee is already in the database"
    }
}

Status Code: 400

Headers: content-type: application/json

Body: 

{

    "error": {
        "name": "BAD_REQUEST",
        "status": 400,
        "message": "Missing Required Parameters"
    }
}

## PATCH /employees/:employeeId

**Pedido**

Headers: content-type: application/json

Path Parameter: employeeId- o identifacor do funcionário

Body: 

{

    "roles": ["Manage Sections"],
    "sections": ["Section 2"],
    "desk": "desk2",
    "name": "Joana Campos"
}

**Resposta**

Status Code: 200

Headers: content-type: application/json

Body: 

{

    "title": "Update an Employee",
    "class": [ "Employee" ],
    "properties": {
        "_id": "joana.campos.786@gmail.com",
        "name": "Joana Campos",
        "picture": "",
        "roles": [ "Manage Sections" ],
        "sections": [ "Section 2" ]
    },
    "links": [
        {
            "rel": [ "self" ],
            "href": "/queuality/api/employees/joana.campos.786@gmail.com"
        },
        {
            "rel": [ "/rel/employees" ],
            "href": "/queuality/api/employees"
        }
    ]
}

Status Code: 400

Headers: content-type: application/json

Body:

{

    "error": {
        "name": "BAD_REQUEST",
        "status": 400,
        "message": "Missing Parameters"
    }
}


Status Code: 404

Headers: content-type: application/json

Body:

{

    "error": {
        "name": "NOT_FOUND",
        "status": 404,
        "message": "The given employee does not exist"
    }
}

## DELETE /employees/:employeeId

**Pedido**

Headers: content-type: application/json

Path Parameter: employeeId- o identificador do funcionário 

**Resposta**

Status Code: 200

Headers: content-type: application/json

Body: 

{

    "title": "Delete an Employee",
    "class": [ "Employee" ],
    "links": [
        {
            "rel": [ "/rel/employees" ],
            "href": "/queuality/api/employees"
        }
    ]
}

Status Code: 404

Headers: content-type: application/json

Body:

{

    "error": {
        "name": "NOT_FOUND",
        "status": 404,
        "message": "The given employee does not exist"
    }
}