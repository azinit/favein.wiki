# Endpoints

## User
- CRUD

## Rate

- CRUD

## Comment
=> Card
- CRUD

## Dashboard
@user-required
- CRUD

## List
@dashboard-required
@user-required
- CRUD

## Card
@list-required
@user-required
- CRUD _(listId: number, name: String, description?: string, content: string)_

## Label
@user-required
=> Card
- CRUD _(name: HEX, color: HEX)_