# Config purposes
Main purpose of using xml config for utility configuration is *uniformity* of datasets at output as importat requirement. This requirement has been formulated due to usually fix count of neuroins in output layer of forward neuronet. So we can't change any parameters of dataset on the fly in case of preparation image-keypoints_list pairs.
# Config overview
## Working parameters
At this moment following parameters are have impact to utility work:
* `img_w` and `img_h` - the sizes that an each image will be resized to. img_w is image width, img_h is image height
* `window_size_w` and `window_size_h` - It's aboout size of window an each image will be show upon
* `source_folder` - The folder that images for marking is store in
* `output_folder` - the folder where the HDF5 file will be save
* `marks_counts` - count of poits that will be marked up
* `file_name` - name of HDF5 file. Should be specitied without file extention (should be specified **only filename**)
* `dataset_name` - name of dataset inside the HDF5 file
### Parameters restrictions:
* `img_w`, `img_h`, `window_size_w`, `window_size_h`, `marks_counts`: Above than zero. Only integer value.
* `source_folder`, `output_folder`: Should not begins with space. The folder mentioned in this tag must be exist. Any string
* `file_name`, `dataset_name`: Any string. Should not begins with space.
* Source folder that stamped in `source_folder` tag should have at least one subdirectory inside with images for marking stored there

Each parameter should not be empty
# Parsing overview
Once the `torch_importer.py` starts mentioned parameters of `config.xml` will be parsed and write down into the memory as regular python variables and the will be used in different segments of this utility. No parameters change during `torch_importer.py` still running will have impact to utility work and will be considered only once the `torch_importer.py` restarted
## Parsing error codes
### Sizes
* imh_h or img_w is lower than zero: `conf_err01`
* imh_h or img_w is not integer: `conf_err011`
* imh_h or img_w is not filled: `conf_err012`
* window_size_h or window_size_w is lower than zero: `conf_err02`
### Folders
* source_folder begins with space: `conf_err04`
* source_folder doesn't exist: `conf_err05`
* output_folder begins with space: `conf_err06`
* output_folder doesn't exist: `conf_err07`
* source_folder tag is empty: `conf_err14`
### Dataset
* marks_counts is lower or equals to zero: `conf_err08`
* marks_counts is not filled: `conf_err09`
* marks_counts is not integer: `conf_err10`
* file_name is empty or starts with space: `conf_err11`
* dataset_name is empty or starts with space: `conf_err12`
* write_mode is empty or equals no 'a' or 'w': `conf_err13`
### source_folder structure
* no subdirectory upon source_folder or no content stored in subdirectory: `imp_err01`