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

## cms::anchorGlobal( [$context] )

It inserts global control point for the whole application. Best practice to put it right after `<body>` tag:

    <html>
       <head>
       ...
       </head>
       <body>
          <?=cms::anchorGlobal()?>
          ...

