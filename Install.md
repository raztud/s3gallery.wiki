1. Clone this repo and setup the configuration files.

```
git clone https://github.com/raztud/s3gallery/
cd s3gallery/s3gallery/
cp amazon.py.template amazon.py
```

In amazon.py fill your [AWS S3](http://docs.aws.amazon.com/general/latest/gr/aws-security-credentials.html) credentials and bucket specific configurations.

Create a file settings_dev.py or settings_prod.py in which you can overwrite Django specific configurations (eg: DATABASES, SITE_ADMIN).

2. Install and configure the mysql database. 

3. Install the dependencies and run the server.
```
cd ..
pip install -r requirements.txt # or sudo pip install -r requirements.txt
python manage.py runserver
```

4. Read [config](config) for more options.
