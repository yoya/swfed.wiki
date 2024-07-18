class SWFEditor

# i/o
 * function [input](SWFEditor.input)(string $swddata)
 * function [output](SWFEditor.output)()

# dump 
 * function [swfInfo](SWFEditor.swfInfo) ()
 * function [getTagList](SWFEditor.getTagList) ()
 * function [getTagDetail](SWFEditor.getTagDetail)(int $seqno)
# header
 * function [getHeaderInfo](SWFEditor.getHeaderInfo) ()
 * function [setHeaderInfo](SWFEditor.setHeaderInfo)(mixed $header_info)

# tag
 * function [getTagData](SWFEditor.getTagData)(int $seqno)
 * function [getTagDataByCID](SWFEditor.getTagDataByCID)(int $cid)
 * function [replaceTagDataByCID](SWFEditor.replaceTagDataByCID)(int $cid, string $data)
 * function [getTagContentsByCID](SWFEditor.getTagContentsByCID)(int $cid)
 * function [replaceTagContentsByCID](SWFEditor.replaceTagContentsByCID)(int $cid, string $data)
 * function [isShapeTagData](SWFEditor.isShapeTagData)(string $data)
 * function [isBitmapTagData](SWFEditor.isBitmapTagData)(string $data)

# sprite
 * function [replaceMovieClip](SWFEditor.replaceMovieClip)(string instance_name, string $swfdata, boolean $unused_cid_purge = true)

# shape
 * function [getShapeData](SWFEditor.getShapeData)(int $shape_id)
 * function [replaceShapeData](SWFEditor.replaceShapeData)(int $shape_id, string $shapedata)
 * function [applyShapeMatrixFactor](SWFEditor.applyShapeMatrixFactor)(int $shape_id, float $scale_x, float $scale_y, float $radian, int $trans_x, int $tranx_y)
 * function [applyShapeRectFactor](SWFEditor.applyShapeRectFactor)(int $shape_id, float $scale_x, float $scale_y, int $trans_x, int $tranx_y)
 * function [setShapeAdjustMode](SWFEditor.setShapeAdjustMode)(int $mode)
 * function [getShapeIdListByBitmapRef](SWFEditor.getShapeIdListByBitmapRef)(int $image_id)

# image
 * function [replaceBitmapData](SWFEditor.replaceBitmapData)(mixed $image_cond, string $bitmapdata, string $alphadata = null, boolean $without_converting = false)
 * function [getJpegData](SWFEditor.getJpegData)(int $image_id)
 * function [getJpegAlpha](SWFEditor.getJpegAlpha)(int $image_id)
 * function [replaceJpegData](SWFEditor.replaceJpegData)(int $image_id, string $jpegdata, string $alphadata = null)
 * function [getPNGData](SWFEditor.getPNGData)(int $image_id)
 * function [replacePNGData](SWFEditor.replacePNGData)(int $image_id, string $pngdata)
 * function [replaceGIFData](SWFEditor.replaceGIFData)(int $image_id, string $gifdata)
 * function [getBitmapSize](SWFEditor.getBitmapSize)(int $image_id)

# text
 * function [getEditString](SWFEditor.getEditString)({string $variable_name|int $edit_id})
 * function [replaceEditString](SWFEditor.replaceEditString)({string $variable_name|int $edit_id}, string $text)

# sound
 * function [getSoundData](SWFEditor.getSoundData)(int $sound_id)
 * function [replaceMLDData](SWFEditor.replaceMLDData)(int $sound_id, string $mlddata)

# action
 * function [setActionVariables](SWFEditor.setActionVariables)(array $vars)
 * function [replaceActionStrings](SWFEditor.replaceActionStrings)(array $vars)

# misc
 * function [setCompressLevel](SWFEditor.setCompressLevel)(integer $level)
 * function [purgeUselessContents](SWFEditor.purgeUselessContents) ()
 * function [rebuild](SWFEditor.rebuild) ()