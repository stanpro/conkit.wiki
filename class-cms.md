# Class cms

Carries all necessary codes to attach CMS functionality to your application.

## cms::loginUrl()

Returns URL to login request for content managers.

## cms::anchor( $context [, $title ] )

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

`$context` is the special object which defines contextual menu for this block/item. See [cms::context()](#cmscontext).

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

## cms::form()

This function creates and returns new unified form object. This form is usually appear in popup box when "Edit" action called. Though developer is free to write any code there we offer this unified form which is easy to setup.

Form object is similar to context menu object. Here were offer sample which demonstrates full nomenclature of methods methods. Not all of them needed in real life. Notice indent in this sample. Smaller indent shows method which control form globally, deeper indent shows methods for one particular field. 

```pho
cms::form() ->
   -> method('post') -> action(core::urlAdd('cms-form-action','save'))
   -> values($data)
    -> hidden('id') -> value($id)
    -> text("headline") -> label('Headline') -> value($block["headline"])
    -> text("subheadline") -> label('SubHeadline') -> value($block["subheadline"])
    -> textarea("text") -> label('Text') -> value($block["text"])
    -> submit('Save')
    -> display()

If names of the form elements match those in data array it can be even easier:

    cms::form() 
    -> method('post') -> action(core::urlAdd('cms-form-action','save'))
    -> data($block)
    -> hidden('id') -> value($id)
    -> text("headline") -> label('Headline')
    -> text("subheadline") -> label('SubHeadline')
    -> textarea("text") -> label('Text')
    -> submit('Save')
    -> display()

See also sample supplied with the code package to understand where and how to use form object.