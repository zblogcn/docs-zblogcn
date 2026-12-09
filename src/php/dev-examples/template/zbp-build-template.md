---
title: Z-BlogPHP 模板重建流程扩展案例
description: 通过 Z-BlogPHP 的 Filter_Plugin_Zbp_BuildTemplate 接口修改模板源码或添加新模板，以实现对实际输出结果的定制和扩展。
keywords:
  - Z-BlogPHP
  - Filter_Plugin_Zbp_BuildTemplate
  - 模板重建
  - 插件接口
  - 模板源码
---

# 模板重建流程扩展

`Filter_Plugin_Zbp_BuildTemplate` 是 Z-BlogPHP 的重新编译模板接口，在 `Zbp::BuildTemplate()`（以及 `BuildTemplateMore()`）中、对模板源码做变更比对之前触发。回调拿到的是当前主题全部未编译模板源码组成的数组（模板名 => 源码），可以批量修改后交由系统继续比对与编译。

## 接口信息

| 接口                              | 参数        | 说明                     |
| --------------------------------- | ----------- | ------------------------ |
| `Filter_Plugin_Zbp_BuildTemplate` | `$template` | Zbp 类的重新编译模板接口 |

## 完整案例

下例演示如何通过模板重建钩子注入新模板，替换模板占位符，以及在现有模板中插入额外资源和内容。

```php
<?php

RegisterPlugin("demoAPP", "ActivePlugin_demoAPP");

function ActivePlugin_demoAPP()
{
    Add_Filter_Plugin('Filter_Plugin_Zbp_BuildTemplate', 'demoAPP_Zbp_BuildTemplate');
}

function demoAPP_Zbp_BuildTemplate(&$templates)
{
    // $templates 是未编译模板源码数组：模板名 => 源码
    // 下边示例可按需组合使用

    // 增加新的模板项 demo-item，实际可在插件内提供 demoAPP/tpl/demo-item.{html,php} 文件并读取使用
    // 模板名以插件标识开头，避免与主题或其他插件冲突，模板内引用 {template:demoAPP_demo-item}
    $templates['demoAPP_demo-item'] = '<p class="demo-item">{$item.name}</p>';

    // 对于主题，template 内的文件会自动加载为模板，但是可以扩展使用，且不用额外加前缀
    // m-foo.php 模板文件为真实模板，前台实际使用 {template:n-foo} 来引用渲染后的内容
    $templates['n-foo'] = ""; // 防止模板不存在时报错，先初始化为空字符串
    if ($zbp->template->HasTemplate('m-foo')) {
        $templates['n-foo'] = $zbp->template->Output('m-foo'); // 实际应该如 demoAPP_RenderItem 一样，通过辅助函数渲染后返回
    }

    // 替换模板中的占位符 {#demo_footer#} 为固定内容
    foreach ($templates as $name => $content) {
        if (strpos($content, '{#demo_footer#}') !== false) {
            $templates[$name] = str_replace(
                '{#demo_footer#}',
                '<p class="demo-footer">由 demoAPP 注入的公共页脚</p>',
                $content
            );
        }
    }

    // 前台引入 CSS 和 JS 资源，这里要用单引号防止模板变量被解析
    $templates['header'] = str_replace('{$header}', '{$header}<link rel="stylesheet" href="/plugin/demoAPP/style.css">', $templates['header']);
    $templates['footer'] = str_replace('{$footer}', '{$footer}<script src="/plugin/demoAPP/script.js"></script>', $templates['footer']);

    // 在文章内容前插入前置固定内容
    $preContent = '<div class="before-content">前置内容</div>';
    foreach (['post-page', 'post-single'] as $name) {
        $templates[$name] = str_replace('{$article.Content}', $preContent . '{$article.Content}', $templates[$name]);
    }
}

// 渲染 demo-item 模板的辅助函数，传入条目对象 $item，返回渲染后的 HTML 字符串
function demoAPP_RenderItem($item)
{
    global $zbp;

    $zbp->template->SetTags('item', $item);
    return $zbp->template->Output('demoAPP_demo-item');
}
```

一些固定内容可以通过这个接口直接注入到模板中，本身也是一种缓存机制，避免每次访问都重复生成相同的 HTML。

可配合 `$zbp->template->Output('模板名')` 直接拿到渲染后的 HTML 内容供后续使用，可避免直接在 PHP 中大段拼接 HTML 代码。

## 注意事项

- 该接口属于编译期接口，只在模板重建时触发：进入后台、开启调试模式、后台执行重建（misc 统计任务，可强制）或安装主题时；前台普通访问不触发，改动需重建模板后生效；
- 清单中的参数 `$template` 实际传入的是 `$zbp->template->templates` 数组（模板名 => 未编译源码），回调须声明为引用（`&$templates`）修改才能生效；
- 接口之后系统会对全部模板源码求 md5 并与缓存比较，回调对源码的修改会改变 md5，从而真正触发重新编译；
- 该接口在 `BuildTemplate()` 与 `BuildTemplateMore()` 中都会触发，同一主题存在多套模板目录时会分别执行；
- 回调面向全部模板源码，注意正则与替换的性能开销，避免每次重建都处理大字符串数组。
