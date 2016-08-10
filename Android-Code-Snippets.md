# Android Snippets

>Android

####Alert
```
    public void showAlert(String title,
                          String alertMsg,
                          String positiveActionName,
                          DialogInterface.OnClickListener positiveAction,
                          String negativeActionName,
                          DialogInterface.OnClickListener negativeAction,
                          boolean dual,
                          boolean cancelable) {

        AlertDialog.Builder builder = new AlertDialog.Builder(this);
        builder.setTitle(title);
        builder.setMessage(alertMsg);
        builder.setCancelable(cancelable);

        if (positiveActionName != null && positiveAction != null) {
            builder.setPositiveButton(positiveActionName, positiveAction);
        } else {

            if (positiveActionName != null) {
                builder.setPositiveButton(positiveActionName, new DialogInterface.OnClickListener() {
                    @Override
                    public void onClick(DialogInterface dialog, int which) {
                    }
                });
            } else {
                builder.setPositiveButton("Ok", new DialogInterface.OnClickListener() {
                    @Override
                    public void onClick(DialogInterface dialog, int which) {

                    }
                });
            }
        }

        if (dual) {
            if (negativeActionName != null && negativeAction != null) {
                builder.setNegativeButton(negativeActionName, negativeAction);
            } else {
                if (negativeActionName != null) {
                    builder.setNegativeButton(negativeActionName, new DialogInterface.OnClickListener() {
                        @Override
                        public void onClick(DialogInterface dialog, int which) {
                        }
                    });
                } else {
                    builder.setNegativeButton("Cancel", new DialogInterface.OnClickListener() {
                        @Override
                        public void onClick(DialogInterface dialog, int which) {

                        }
                    });
                }
            }
        }

        AlertDialog alertDialog = builder.create();
        alertDialog.show();
    }

    protected void showSimpleAlert(String title, String message) {
        if (!this.isFinishing()) {
            AlertDialog.Builder builder = new AlertDialog.Builder(this);
            builder.setTitle(title).setMessage(message).setPositiveButton("OK", null).show();
        }
    }
```
####Progress Dialog
```
    private ProgressDialog dialog = null;

    public void showProgressDialog(String message, String title, Boolean... setCancelable) {
        if (dialog == null) dialog = new ProgressDialog(this);
        dialog.setMessage(message);
        dialog.setTitle(title);
        try {
            if (setCancelable != null && setCancelable.length > 0) {
                dialog.setCancelable(setCancelable[0]);
            } else {
                dialog.setCancelable(true);
            }

        } catch (Exception ex1) {
            dialog.setCancelable(true);
        }
        try {
            if (!dialog.isShowing()) dialog.show();
        } catch (Exception e) {
            Log.e(TAG, e.toString());
        }
    }
```
####Converters - dp > px and px > dp
```
    - Util.java
    public static float dpFromPx(Context context, final float px) {
        return px / context.getResources().getDisplayMetrics().density;
    }

    public static float pxFromDp(Context context, final float dp) {
        return dp * context.getResources().getDisplayMetrics().density;
    }
```
```
    - BaseActivity.class
    public float dpFromPx(final float px) {
        return px / this.getResources().getDisplayMetrics().density;
    }

    public float pxFromDp(final float dp) {
        return dp * this.getResources().getDisplayMetrics().density;
    }
```

####Keyboard
```
    - Util.java
    public static void HideKeyboard(Context context) {
        try {
            InputMethodManager imm = (InputMethodManager) ((MainActivity) context).getSystemService(context.INPUT_METHOD_SERVICE);
            imm.hideSoftInputFromWindow(((MainActivity) context).getCurrentFocus().getWindowToken(), 0);
        } catch (Exception e) {
            Log.d(TAG, "HideKeyboard: " + e.getLocalizedMessage());
        }
    }
```
```
    - BaseActivity.class
    public void hideKeyboard() {
        imm.hideSoftInputFromWindow(
                getWindow().getDecorView().findViewById(android.R.id.content).getWindowToken(), 0);
    }
```
####Typeface
```
    public static void setTypefaces(Typeface typeface, TextView... textViews) {
        for (TextView tv : textViews) {
            tv.setTypeface(typeface);
        }
    }

    public static void setTypefaces(Typeface typeface, Button... buttons) {
        for (Button btn : buttons) {
            btn.setTypeface(typeface);
        }
    }

    public static void setTypefaces(Typeface typeface, EditText... editTexts) {
        for (EditText et : editTexts) {
            et.setTypeface(typeface);
        }
    }

    public static void setTypefaces(Typeface typeface, CheckBox... checkBoxes) {
        for (CheckBox cb : checkBoxes) {
            cb.setTypeface(typeface);
        }
    }
```
####DISPATCH INTENT METHODS (Camera/Video/Gallery)
```
    private String mCurrentPhotoPath;

    public static final int REQUEST_TAKE_PICTURE = 1;
    public static final int REQUEST_PICK_PHOTO = 2;
    public static final int REQUEST_IMAGE_CHOOSER = 3;
    public static final int REQUEST_VIDEO_CHOOSER = 4;
    
    public static final int REQUEST_PERMISSION_TAKE_PICTURE = 11;
    public static final int REQUEST_PERMISSION_PICK_PHOTO = 12;
    public static final int REQUEST_PERMISSION_IMAGE_CHOOSER = 13;
    public static final int REQUEST_PERMISSION_VIDEO_CHOOSER = 14;
    public static final int REQUEST_PERMISSION_READ_WRITE_STORAGE = 15;

    public static String[] PERMISSIONS_TAKE_PICTURE = {Manifest.permission.CAMERA, Manifest.permission.READ_EXTERNAL_STORAGE};
    public static String[] PERMISSIONS_IMAGE_CHOOSER = {Manifest.permission.CAMERA, Manifest.permission.READ_EXTERNAL_STORAGE};
    public static String[] PERMISSIONS_READ_WRITE_STORAGE = {Manifest.permission.READ_EXTERNAL_STORAGE, Manifest.permission.WRITE_EXTERNAL_STORAGE};
    protected static String[] PERMISSIONS_PICK_PHOTO = {Manifest.permission.READ_EXTERNAL_STORAGE};
    protected static String[] PERMISSIONS_VIDEO_CHOOSER = {Manifest.permission.CAMERA,Manifest.permission.READ_EXTERNAL_STORAGE};
    
      @Override
    public void onRequestPermissionsResult(int requestCode, String[] permissions, int[] grantResults) {
        super.onRequestPermissionsResult(requestCode, permissions, grantResults);
        dismissProgressDialog();
        switch (requestCode) {
            case REQUEST_PERMISSION_PICK_PHOTO: {
                if (grantResults[0] == PackageManager.PERMISSION_GRANTED) {
                    dispatchPickPhotoIntent();
                } else {
                    showToast("You cannot send images unless you allow humOS access to the photos on your device...");
                }
                return;
            }
            case REQUEST_PERMISSION_TAKE_PICTURE: {
                if (grantResults[0] == PackageManager.PERMISSION_GRANTED) {
                    dispatchTakePictureIntent();
                } else {
                    showToast("You cannot take and send images unless you allow humOS access to the camera on your device...");
                }
                return;
            }
            case REQUEST_PERMISSION_IMAGE_CHOOSER: {
                if (grantResults[0] == PackageManager.PERMISSION_GRANTED) {
                    dispatchImageChooserIntent();
                } else {
                    showToast("You cannot take and send images unless you allow humOS access to the camera and files on your device...");
                }
                return;
            }
            case REQUEST_PERMISSION_VIDEO_CHOOSER: {
                if (grantResults[0] == PackageManager.PERMISSION_GRANTED) {
                    dispatchVideoChooserIntent();
                } else {
                    showToast("You cannot take and send images unless you allow humOS access to the camera and files on your device...");
                }
                return;
            }
        }
    }
    
    protected void dispatchTakePictureIntent() {
        int camPermission = ActivityCompat.checkSelfPermission(this, Manifest.permission.CAMERA);
        int storePermission = ActivityCompat.checkSelfPermission(this, Manifest.permission.WRITE_EXTERNAL_STORAGE);

        if (camPermission != PackageManager.PERMISSION_GRANTED || storePermission != PackageManager.PERMISSION_GRANTED) {
            ActivityCompat.requestPermissions(
                    this,
                    PERMISSIONS_TAKE_PICTURE,
                    REQUEST_PERMISSION_TAKE_PICTURE);
        } else {
            Intent takePictureIntent = new Intent(MediaStore.ACTION_IMAGE_CAPTURE);
            if (takePictureIntent.resolveActivity(getPackageManager()) != null) {
                File photoFile = createFile(Message.IMAGE);
                if (photoFile != null) {
                    takePictureIntent.putExtra(MediaStore.EXTRA_OUTPUT, Uri.fromFile(photoFile));
                    startActivityForResult(takePictureIntent, REQUEST_TAKE_PICTURE);
                }
            } else {
                showToast("You can't take pictures...");
            }
        }
    }

    public void dispatchPickPhotoIntent() {
        // Check if we have write permission
        int permission = ActivityCompat.checkSelfPermission(this, Manifest.permission.WRITE_EXTERNAL_STORAGE);

        if (permission != PackageManager.PERMISSION_GRANTED) {
            Log.e(TAG, "Permission not granted, granting now...");
            // We don't have permission so prompt the user
            ActivityCompat.requestPermissions(
                    this,
                    PERMISSIONS_PICK_PHOTO,
                    REQUEST_PERMISSION_PICK_PHOTO
            );
        } else {
            Intent pickPhoto = new Intent(Intent.ACTION_PICK, MediaStore.Images.Media.EXTERNAL_CONTENT_URI);
            startActivityForResult(pickPhoto, REQUEST_PICK_PHOTO);
        }
    }

    public void dispatchImageChooserIntent() {
        int permission = ActivityCompat.checkSelfPermission(this, Manifest.permission.CAMERA);

        if (permission != PackageManager.PERMISSION_GRANTED) {
            ActivityCompat.requestPermissions(
                    this,
                    PERMISSIONS_IMAGE_CHOOSER,
                    REQUEST_PERMISSION_IMAGE_CHOOSER);
        } else {
            Intent pickImageIntent = new Intent(Intent.ACTION_PICK, MediaStore.Images.Media.EXTERNAL_CONTENT_URI);
            pickImageIntent.putExtra("pick", true);

            Intent takePictureIntent = new Intent(MediaStore.ACTION_IMAGE_CAPTURE);
            takePictureIntent.putExtra("pick", false);

            String pickTitle = "Choose Action";
            Intent chooserIntent = Intent.createChooser(pickImageIntent, pickTitle);
            chooserIntent.putExtra(Intent.EXTRA_INITIAL_INTENTS, new Intent[]{takePictureIntent});

            if (takePictureIntent.resolveActivity(getPackageManager()) != null) {
                File photoFile = createFile(Message.IMAGE);
                if (photoFile != null) {
                    takePictureIntent.putExtra(MediaStore.EXTRA_OUTPUT, Uri.fromFile(photoFile));
                    startActivityForResult(chooserIntent, REQUEST_IMAGE_CHOOSER);
                } else {
                    startActivityForResult(pickImageIntent, REQUEST_IMAGE_CHOOSER);
                }
            } else {
                startActivityForResult(pickImageIntent, REQUEST_IMAGE_CHOOSER);
            }
        }
    }

    public void dispatchVideoChooserIntent() {
        int permission = ActivityCompat.checkSelfPermission(this, Manifest.permission.CAMERA);

        if (permission != PackageManager.PERMISSION_GRANTED) {
            ActivityCompat.requestPermissions(
                    this,
                    PERMISSIONS_VIDEO_CHOOSER,
                    REQUEST_PERMISSION_VIDEO_CHOOSER);
        } else {
            Intent pickVideoIntent = new Intent(Intent.ACTION_PICK, MediaStore.Video.Media.EXTERNAL_CONTENT_URI);

            Intent takeVideoIntent = new Intent(MediaStore.ACTION_VIDEO_CAPTURE);
            takeVideoIntent.putExtra(MediaStore.EXTRA_DURATION_LIMIT, 30);

            String pickTitle = "Choose Action";
            Intent chooserIntent = Intent.createChooser(pickVideoIntent, pickTitle);
            chooserIntent.putExtra(Intent.EXTRA_INITIAL_INTENTS, new Intent[]{takeVideoIntent});

            if (takeVideoIntent.resolveActivity(getPackageManager()) != null) {
                if (takeVideoIntent.resolveActivity(getPackageManager()) != null) {
                    File photoFile = createFile(Message.VIDEO);
                    if (photoFile != null) {
                        takeVideoIntent.putExtra(MediaStore.EXTRA_OUTPUT, Uri.fromFile(photoFile));
                        startActivityForResult(chooserIntent, REQUEST_VIDEO_CHOOSER);
                    } else {
                        startActivityForResult(takeVideoIntent, REQUEST_VIDEO_CHOOSER);
                    }
                } else {
                    startActivityForResult(takeVideoIntent, REQUEST_VIDEO_CHOOSER);
                }
            } else {
                startActivityForResult(pickVideoIntent, REQUEST_VIDEO_CHOOSER);
            }
        }
    }
    
    private File createFile(String type) {
        getMediaDirectory();
        String imageFileName = Constant.SIKKA_NET + "-" + System.currentTimeMillis();
        File storageDir = new File(Environment.getExternalStorageDirectory() + "/" + Constant.SIKKA_NET);
        if (!storageDir.exists())
            storageDir.mkdir();
        File image = null;
        try {
            image = File.createTempFile(imageFileName, Message.IMAGE.equals(type) ? ".jpg" : ".mp4", storageDir);
        } catch (IOException e) {
            Log.e(TAG, "Error in createImageFile: " + e.getMessage());
        }
        setCurrentPhotoPath(image.getAbsolutePath());
        return image;
    }
    
    public File getMediaDirectory() {
        File mediaDirectory = new File(getApplicationContext().getFilesDir() + "/" + Constant.SIKKA_NET + "/");
        if (!mediaDirectory.exists())
            mediaDirectory.mkdirs();
        return mediaDirectory;
    }

    
```
>Java

#### Null Check
```
    public static boolean isNotNullAndNotEmpty(String string) {
        return string != null && !string.isEmpty();
    }

    public static boolean isNotNullAndNotEmpty(List list) {
        return list != null && !list.isEmpty();
    }
```
#### Base64 Decoder and Encoder
```
    public static String stringToBase64(String string) {
        byte[] data = new byte[0];
        try {
            data = string.getBytes("UTF-8");
        } catch (UnsupportedEncodingException e) {
            e.printStackTrace();
        }
        String base64 = Base64.encodeToString(data, Base64.DEFAULT);
        return base64.trim();
    }

    public static String base64ToString(String base64) {
        String text = null;
        byte[] data = Base64.decode(base64.replace("\n", ""), Base64.DEFAULT);
        try {
            text = new String(data, "UTF-8");
        } catch (UnsupportedEncodingException e) {
            e.printStackTrace();
        }
        return text;
    }
```
#### NETWORK
```
public static String readInputStream(InputStream stream) throws IOException {
        try {
            int intChar;
            StringBuilder responseBuilder = new StringBuilder();
            while ((intChar = stream.read()) != -1) responseBuilder.append((char) intChar);
            return responseBuilder.toString();
        } finally {
            if (stream != null) stream.close();
        }
    }
```
####Check Network Availability
```
    public boolean isNetworkAvailable() {
        ConnectivityManager cn = (ConnectivityManager) getSystemService(Context.CONNECTIVITY_SERVICE);
        NetworkInfo nf = cn.getActiveNetworkInfo();
        return nf != null && nf.isConnected();
    }
```
