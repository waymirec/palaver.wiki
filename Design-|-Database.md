# Permissions / Capabilities
https://dbdiagram.io/d
`// Use DBML to define your database structure
// Docs: https://dbml.dbdiagram.io/docs

Table ROLE {
  id urn [primary key]
  name integer [not null, unique]
  parent_id urn
}

Table CAPABILITY {
  id urn [primary key]
  name String [not null, unique]
}

Table PERMISSION {
  id urn [primary key]
  resource_id urn 
  capability_id urn
  indexes {
    (resource_id, capability_id) [unique]
  }
}

Table ROLE_USER {
  role_id urn
  user_id urn
  indexes {
    (role_id, user_id) [pk]
  }
}

Table ROLE_PERMISSION {
  role_id urn
  permission_id urn
  indexes {
    (role_id, permission_id) [pk]
  }
}



Ref: ROLE.parent_id > ROLE.id

Ref: PERMISSION.capability_id > CAPABILITY.id

Ref: ROLE_USER.role_id > ROLE.id

Ref: ROLE_PERMISSION.role_id > ROLE.id
Ref: ROLE_PERMISSION.permission_id > PERMISSION.id
`