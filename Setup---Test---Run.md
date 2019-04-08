## App setup:
1. Install required dependencies
```
npm install
```
2. Create db & tables in mysql (must be in folder where schema.sql is kept)
```
mysql -u root
```
```
source schema.sql
```
3. Seed data into mysql dbs
```
npm run seed-db
```

***

## Run Test
1. Run a testing framework, Jest, on tests written in "./src/components"
```
npm run test
```

***

## Run App:
1. Boot up server and have nodemon restart server on changes
```
npm start 
```
2. Run webpack, which watches and complies jsx to js.
```
npm react-dev
```

