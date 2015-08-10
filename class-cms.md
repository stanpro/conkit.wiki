# Class cms

Carries all necessary codes to attach CMS functionality to your application.

## cms::loginUrl()

Returns URL to login request for content managers.

## cms::anchor( $context [, $title] )

This function inserts control point on top of block which you may manipulate. Place it right before that block or item which is CMS-ediable.

    ...
    <?=cms::anchor($context)?>
    <img ...>
    ...
    <?=cms::anchor($context)?>
    <div>
       ...
    </div>
    ...

`$context` is the special object which defines contextual menu for this block/item. See `cms::context()`.

## cms::anchorGlobal( [$context] )

It inserts global control point for the whole application. Best practice to put it right after `<body>` tag:

    <html>
       <head>
       ...
       </head>
       <body>
          <?=cms::anchorGlobal()?>
          ...

## cms::admin( [$attr] )

Returns username of the currently logged in content manager. if `$attr` is given it returns value of that user-defined attribute (to get level of access, etc.). All attributes and rules only custom defined by the application developer. 

## cms::context()

This function creates and returns new context menu object. See how it works on samples:

    $c= cms::context() 
        -> label('Edit') -> icon('edit') 
            -> popup(core::url('edit-block','id',1)) 
            -> popuptitle('Edit text block 1');
        -> label('Delete') -> icon('delete') 
            -> url(core::url('delete-block','id',1)) 

.

    $c= cms::context();
    $c-> label('Upload new image') -> icon('file_upload') -> popup(core::url('upload-image'));
    if (core::req('.hide-image'))
    { 
        $c-> label('Unhide image') -> icon('visibility_on') -> url(core::url('unhide-image'));
    }
    else
    {
        $c-> label('Hide image') -> icon('visibility_off') -> url(core::url('hide-image'));
    }

For the icon codes refer to [Google Material icons](https://www.google.com/design/icons/)