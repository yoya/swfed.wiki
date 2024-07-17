class SWFEditor

# i/o
 * function [[input>SWFEditor.input]](string $swddata)
 * function [[output>SWFEditor.output]] ()

# dump 
 * function [[SWFEditor.swfInfo swfInfo]] ()
 * function [[SWFEditor.getTagList getTagList]] ()
 * function [[SWFEditor.getTagDetail getTagDetail]](int $seqno)
# header
 * function [[SWFEditor.getHeaderInfo getHeaderInfo]] ()
 * function [[SWFEditor.setHeaderInfo setHeaderInfo]](mixed $header_info)

# tag
 * function [[SWFEditor.getTagData getTagData]](int $seqno)
 * function [[SWFEditor.getTagDataByCID getTagDataByCID]](int $cid)
 * function [[SWFEditor.replaceTagDataByCID replaceTagDataByCID]](int $cid, string $data)
 * function [[SWFEditor.getTagContentsByCID getTagContentsByCID]](int $cid)
 * function [[SWFEditor.replaceTagContentsByCID replaceTagContentsByCID]](int $cid, string $data)
 * function [[SWFEditor.isShapeTagData isShapeTagData]](string $data)
 * function [[SWFEditor.isBitmapTagData isBitmapTagData]](string $data)

# sprite
 * function [[SWFEditor.replaceMovieClip replaceMovieClip]](string instance_name, string $swfdata, boolean $unused_cid_purge = true)

# shape
 * function [[SWFEditor.getShapeData getShapeData]](int $shape_id)
 * function [[SWFEditor.replaceShapeData replaceShapeData]](int $shape_id, string $shapedata)
 * function [[SWFEditor.applyShapeMatrixFactor applyShapeMatrixFactor]](int $shape_id, float $scale_x, float $scale_y, float $radian, int $trans_x, int $tranx_y)
 * function [[SWFEditor.applyShapeRectFactor applyShapeRectFactor]](int $shape_id, float $scale_x, float $scale_y, int $trans_x, int $tranx_y)
 * function [[SWFEditor.setShapeAdjustMode setShapeAdjustMode]](int $mode)
 * function [[SWFEditor.getShapeIdListByBitmapRef getShapeIdListByBitmapRef]](int $image_id)

# image
 * function [[SWFEditor.replaceBitmapData replaceBitmapData]](mixed $image_cond, string $bitmapdata, string $alphadata = null, boolean $without_converting = false)
 * function [[SWFEditor.getJpegData getJpegData]](int $image_id)
 * function [[SWFEditor.getJpegAlpha getJpegAlpha]](int $image_id)
 * function [[SWFEditor.replaceJpegData replaceJpegData]](int $image_id, string $jpegdata, string $alphadata = null)
 * function [[SWFEditor.getPNGData getPNGData]](int $image_id)
 * function [[SWFEditor.replacePNGData replacePNGData]](int $image_id, string $pngdata)
 * function [[SWFEditor.replaceGIFData replaceGIFData]](int $image_id, string $gifdata)
 * function [[SWFEditor.getBitmapSize getBitmapSize]](int $image_id)

# text
 * function [[SWFEditor.getEditString getEditString]]({string $variable_name|int $edit_id})
 * function [[SWFEditor.replaceEditString replaceEditString]]({string $variable_name|int $edit_id}, string $text)

# sound
 * function [[SWFEditor.getSoundData getSoundData]](int $sound_id)
 * function [[SWFEditor.replaceMLDData replaceMLDData]](int $sound_id, string $mlddata)

# action
 * function [[SWFEditor.setActionVariables setActionVariables]](array $vars)
 * function [[SWFEditor.replaceActionStrings replaceActionStrings]](array $vars)

# misc
 * function [[SWFEditor.setCompressLevel setCompressLevel]](integer $level)
 * function [[SWFEditor.purgeUselessContents purgeUselessContents]] ()
 * function [[SWFEditor.rebuild rebuild]] ()

class SWFEditor

# i/o
 * function [[SWFEditor.input input]](string $swddata)
 * function [[SWFEditor.output output]] ()

# dump 
 * function [[SWFEditor.swfInfo swfInfo]] ()
 * function [[SWFEditor.getTagList getTagList]] ()
 * function [[SWFEditor.getTagDetail getTagDetail]](int $seqno)
# header
 * function [[SWFEditor.getHeaderInfo getHeaderInfo]] ()
 * function [[SWFEditor.setHeaderInfo setHeaderInfo]](mixed $header_info)

# tag
 * function [[SWFEditor.getTagData getTagData]](int $seqno)
 * function [[SWFEditor.getTagDataByCID getTagDataByCID]](int $cid)
 * function [[SWFEditor.replaceTagDataByCID replaceTagDataByCID]](int $cid, string $data)
 * function [[SWFEditor.getTagContentsByCID getTagContentsByCID]](int $cid)
 * function [[SWFEditor.replaceTagContentsByCID replaceTagContentsByCID]](int $cid, string $data)
 * function [[SWFEditor.isShapeTagData isShapeTagData]](string $data)
 * function [[SWFEditor.isBitmapTagData isBitmapTagData]](string $data)

# sprite
 * function [[SWFEditor.replaceMovieClip replaceMovieClip]](string instance_name, string $swfdata, boolean $unused_cid_purge = true)

# shape
 * function [[SWFEditor.getShapeData getShapeData]](int $shape_id)
 * function [[SWFEditor.replaceShapeData replaceShapeData]](int $shape_id, string $shapedata)
 * function [[SWFEditor.applyShapeMatrixFactor applyShapeMatrixFactor]](int $shape_id, float $scale_x, float $scale_y, float $radian, int $trans_x, int $tranx_y)
 * function [[SWFEditor.applyShapeRectFactor applyShapeRectFactor]](int $shape_id, float $scale_x, float $scale_y, int $trans_x, int $tranx_y)
 * function [[SWFEditor.setShapeAdjustMode setShapeAdjustMode]](int $mode)
 * function [[SWFEditor.getShapeIdListByBitmapRef getShapeIdListByBitmapRef]](int $image_id)

# image
 * function [[SWFEditor.replaceBitmapData replaceBitmapData]](mixed $image_cond, string $bitmapdata, string $alphadata = null, boolean $without_converting = false)
 * function [[SWFEditor.getJpegData getJpegData]](int $image_id)
 * function [[SWFEditor.getJpegAlpha getJpegAlpha]](int $image_id)
 * function [[SWFEditor.replaceJpegData replaceJpegData]](int $image_id, string $jpegdata, string $alphadata = null)
 * function [[SWFEditor.getPNGData getPNGData]](int $image_id)
 * function [[SWFEditor.replacePNGData replacePNGData]](int $image_id, string $pngdata)
 * function [[SWFEditor.replaceGIFData replaceGIFData]](int $image_id, string $gifdata)
 * function [[SWFEditor.getBitmapSize getBitmapSize]](int $image_id)

# text
 * function [[SWFEditor.getEditString getEditString]]({string $variable_name|int $edit_id})
 * function [[SWFEditor.replaceEditString replaceEditString]]({string $variable_name|int $edit_id}, string $text)

# sound
 * function [[SWFEditor.getSoundData getSoundData]](int $sound_id)
 * function [[SWFEditor.replaceMLDData replaceMLDData]](int $sound_id, string $mlddata)

# action
 * function [[SWFEditor.setActionVariables setActionVariables]](array $vars)
 * function [[SWFEditor.replaceActionStrings replaceActionStrings]](array $vars)

# misc
 * function [[SWFEditor.setCompressLevel setCompressLevel]](integer $level)
 * function [[SWFEditor.purgeUselessContents purgeUselessContents]] ()
 * function [[SWFEditor.rebuild rebuild]] ()

