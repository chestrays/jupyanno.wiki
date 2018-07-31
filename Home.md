Welcome to the jupyanno wiki!

## Creating a new task
```
annotation_task = {
    'auth': {'dbuser': 'web_demo', 
             'dbpassword': 'webdemo1', 
             'full_mongo_uri': 'mongodb://{dbuser}:{dbpassword}@ds161411.mlab.com:61411/jupyanno_demo',
             'dburl': 'ds161411.mlab.com',
             'dbport': 61411,
             'dbname': 'jupyanno_demo'
            },
    'dataset': {
        'image_path': 'Image Index', # column name
        'output_labels': 'Finding Labels', # column name
        'dataframe': ds_df.to_dict(),
        'base_image_directory': 'sample_data' # path
    }
}
```

## PyMongo Setup
```
client = MongoClient(annotation_task['auth']['dburl'], 
                     annotation_task['auth']['dbport'])
db = client[annotation_task['auth']['dbname']]
collection = db['annotations']
collection.insert_one({'junk': 123})
```