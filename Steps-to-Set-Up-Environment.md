1. Clone Repo
2. Create some virtual environment (or use an existing one you don't mind muddying up a bit... We went ahead and used env_full we built in class)
3. Pip install -r requirements.txt
5. create folder "validation" with sub folders "annots" and "images"
6. run `create_validation_set.sh --image_path --annots_path --n_images_for_val --validation_path`
> Note we did 100 for --n_images_for_val because it's 20% of the 500 images we have per label
7. Update the following fields in the config file
* labels
* train_image_folder
* train_annot_folder
* cache_name
* saved_weights_name
* valid_image_folder
* valid_annot_folder
* cache_name
* gpus
8. Download backend.h at https://bit.ly/39rLNoE
9. Place in root directory
10. run `python gen_anchors.py -c config.json`
11. Copy values to anchors in config.json
12. run `python train.py -c config.json`
13. Go make some coffee because it's going to be training for a while.