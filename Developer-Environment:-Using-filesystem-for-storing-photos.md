To use the local filesystem to store photos instead of the default S3 storage:

1. in app/uploaders/image_uploader.rb, change 'storage :fog' to 'storage :file'
2. in config/initializers/carrierwave.rb, make first line '=begin' and last line '=end' to comment out

Restart server and new photo files will be stored in public/uploads/photo

