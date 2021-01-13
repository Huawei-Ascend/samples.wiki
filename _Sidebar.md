- <details>
  <summary>开发分享</summary>

  - [基于DeblurGAN的模糊图像变清晰应用开发（从训练到推理端到端）](%E5%9F%BA%E4%BA%8EDeblurGAN%E7%9A%84%E6%A8%A1%E7%B3%8A%E5%9B%BE%E5%83%8F%E5%8F%98%E6%B8%85%E6%99%B0%E5%BA%94%E7%94%A8%E5%BC%80%E5%8F%91%EF%BC%88%E4%BB%8E%E8%AE%AD%E7%BB%83%E5%88%B0%E6%8E%A8%E7%90%86%E7%AB%AF%E5%88%B0%E7%AB%AF%EF%BC%89)
  - [超高分辨率图像修复应用开发指南（端到端）](%E8%B6%85%E9%AB%98%E5%88%86%E8%BE%A8%E7%8E%87%E5%9B%BE%E5%83%8F%E4%BF%AE%E5%A4%8D%E5%BA%94%E7%94%A8%E5%BC%80%E5%8F%91%E6%8C%87%E5%8D%97%EF%BC%88%E7%AB%AF%E5%88%B0%E7%AB%AF%EF%BC%89)
- <details>
  <summary>常见问题定位</summary>

  - [Introduction](Introduction)
  - <details>
    <summary>模型转换</summary>

    - [insert_op_conf 参数指定的 aipp 配置文件校验失败导致转换失败](insert_op_conf%20%E5%8F%82%E6%95%B0%E6%8C%87%E5%AE%9A%E7%9A%84%20aipp%20%E9%85%8D%E7%BD%AE%E6%96%87%E4%BB%B6%E6%A0%A1%E9%AA%8C%E5%A4%B1%E8%B4%A5%E5%AF%BC%E8%87%B4%E8%BD%AC%E6%8D%A2%E5%A4%B1%E8%B4%A5)
    - [insert_op_conf 参数文件路径不存在导致转换失败](insert_op_conf%20%E5%8F%82%E6%95%B0%E6%96%87%E4%BB%B6%E8%B7%AF%E5%BE%84%E4%B8%8D%E5%AD%98%E5%9C%A8%E5%AF%BC%E8%87%B4%E8%BD%AC%E6%8D%A2%E5%A4%B1%E8%B4%A5)
    - [缺省 input_shape 参数导致转换失败](%E7%BC%BA%E7%9C%81%20input_shape%20%E5%8F%82%E6%95%B0%E5%AF%BC%E8%87%B4%E8%BD%AC%E6%8D%A2%E5%A4%B1%E8%B4%A5)
    - [算子 infershape 失败导致模型转换失败](%E7%AE%97%E5%AD%90%20infershape%20%E5%A4%B1%E8%B4%A5%E5%AF%BC%E8%87%B4%E6%A8%A1%E5%9E%8B%E8%BD%AC%E6%8D%A2%E5%A4%B1%E8%B4%A5)
    - [input_fp16_nodes 参数指定的节点名字不存在](input_fp16_nodes%20%E5%8F%82%E6%95%B0%E6%8C%87%E5%AE%9A%E7%9A%84%E8%8A%82%E7%82%B9%E5%90%8D%E5%AD%97%E4%B8%8D%E5%AD%98%E5%9C%A8)
    - [out_nodes 参数输入校验失败导致转换失败](out_nodes%20%E5%8F%82%E6%95%B0%E8%BE%93%E5%85%A5%E6%A0%A1%E9%AA%8C%E5%A4%B1%E8%B4%A5%E5%AF%BC%E8%87%B4%E8%BD%AC%E6%8D%A2%E5%A4%B1%E8%B4%A5)
    - [out_nodes 参数指定的输出节点不存在](out_nodes%20%E5%8F%82%E6%95%B0%E6%8C%87%E5%AE%9A%E7%9A%84%E8%BE%93%E5%87%BA%E8%8A%82%E7%82%B9%E4%B8%8D%E5%AD%98%E5%9C%A8)
    - [目标模型中因为未找到算子归属引擎导致转换失败](%E7%9B%AE%E6%A0%87%E6%A8%A1%E5%9E%8B%E4%B8%AD%E5%9B%A0%E4%B8%BA%E6%9C%AA%E6%89%BE%E5%88%B0%E7%AE%97%E5%AD%90%E5%BD%92%E5%B1%9E%E5%BC%95%E6%93%8E%E5%AF%BC%E8%87%B4%E8%BD%AC%E6%8D%A2%E5%A4%B1%E8%B4%A5)
    - [dynamic_image_size 或 dynamic_batch_size 设置分辨率数值过大或档位过多导致运行环境异常缓慢](dynamic_image_size%20%E6%88%96%20dynamic_batch_size%20%E8%AE%BE%E7%BD%AE%E5%88%86%E8%BE%A8%E7%8E%87%E6%95%B0%E5%80%BC%E8%BF%87%E5%A4%A7%E6%88%96%E6%A1%A3%E4%BD%8D%E8%BF%87%E5%A4%9A%E5%AF%BC%E8%87%B4%E8%BF%90%E8%A1%8C%E7%8E%AF%E5%A2%83%E5%BC%82%E5%B8%B8%E7%BC%93%E6%85%A2)
    - [算子找不到算子信息库导致模型转换失败](%E7%AE%97%E5%AD%90%E6%89%BE%E4%B8%8D%E5%88%B0%E7%AE%97%E5%AD%90%E4%BF%A1%E6%81%AF%E5%BA%93%E5%AF%BC%E8%87%B4%E6%A8%A1%E5%9E%8B%E8%BD%AC%E6%8D%A2%E5%A4%B1%E8%B4%A5)
    - [算子信息库中缺少算子](%E7%AE%97%E5%AD%90%E4%BF%A1%E6%81%AF%E5%BA%93%E4%B8%AD%E7%BC%BA%E5%B0%91%E7%AE%97%E5%AD%90)
    - [目标模型中包含算子原型库未注册的算子](%E7%9B%AE%E6%A0%87%E6%A8%A1%E5%9E%8B%E4%B8%AD%E5%8C%85%E5%90%AB%E7%AE%97%E5%AD%90%E5%8E%9F%E5%9E%8B%E5%BA%93%E6%9C%AA%E6%B3%A8%E5%86%8C%E7%9A%84%E7%AE%97%E5%AD%90)
    </details>
  - <details>
    <summary>精度分析</summary>

    - [模型精度比对工具使用指导（命令行方式）——pb篇](%E6%A8%A1%E5%9E%8B%E7%B2%BE%E5%BA%A6%E6%AF%94%E5%AF%B9%E5%B7%A5%E5%85%B7%E4%BD%BF%E7%94%A8%E6%8C%87%E5%AF%BC%EF%BC%88%E5%91%BD%E4%BB%A4%E8%A1%8C%E6%96%B9%E5%BC%8F%EF%BC%89%E2%80%94%E2%80%94pb%E7%AF%87)
    </details>
  - <details>
    <summary>工具使用</summary>

    - [【Profiling报错】[1.32.0.0 版本] sample-classification例程Profiling报错](%E3%80%90Profiling%E6%8A%A5%E9%94%99%E3%80%91%5B1.32.0.0%20%E7%89%88%E6%9C%AC%5D%20sample-classification%E4%BE%8B%E7%A8%8BProfiling%E6%8A%A5%E9%94%99)
    - [【MindStudio】【安装】报错  lack of _sqlite3 module](%E3%80%90MindStudio%E3%80%91%E3%80%90%E5%AE%89%E8%A3%85%E3%80%91%E6%8A%A5%E9%94%99%20%20lack%20of%20_sqlite3%20module)
    </details>
  - <details>
    <summary>环境搭建</summary>

    - [推理环境下跑应用报错：tsdaemon_add_to_usermemory.sh执行错误](%E6%8E%A8%E7%90%86%E7%8E%AF%E5%A2%83%E4%B8%8B%E8%B7%91%E5%BA%94%E7%94%A8%E6%8A%A5%E9%94%99%EF%BC%9Atsdaemon_add_to_usermemory.sh%E6%89%A7%E8%A1%8C%E9%94%99%E8%AF%AF)
    - [【Atlas 200DK产品】【MindStudio功能】选择Toolkit开套件包安装路径失败](%E3%80%90Atlas%20200DK%E4%BA%A7%E5%93%81%E3%80%91%E3%80%90MindStudio%E5%8A%9F%E8%83%BD%E3%80%91%E9%80%89%E6%8B%A9Toolkit%E5%BC%80%E5%A5%97%E4%BB%B6%E5%8C%85%E5%AE%89%E8%A3%85%E8%B7%AF%E5%BE%84%E5%A4%B1%E8%B4%A5)
    </details>
  - <details>
    <summary>性能优化</summary>

    - [使用MindStudio的Profiling进行性能分析](%E4%BD%BF%E7%94%A8MindStudio%E7%9A%84Profiling%E8%BF%9B%E8%A1%8C%E6%80%A7%E8%83%BD%E5%88%86%E6%9E%90)
    </details>
  - <details>
    <summary>模型量化</summary>

    - [ShuffleNet模型转换时无法进行8bit量化](ShuffleNet%E6%A8%A1%E5%9E%8B%E8%BD%AC%E6%8D%A2%E6%97%B6%E6%97%A0%E6%B3%95%E8%BF%9B%E8%A1%8C8bit%E9%87%8F%E5%8C%96)
    </details>
- <details>
  <summary>案例详细介绍</summary>

  - [人脸检测](%E4%BA%BA%E8%84%B8%E6%A3%80%E6%B5%8B)
  - [模型前处理剪裁参考](%E6%A8%A1%E5%9E%8B%E5%89%8D%E5%A4%84%E7%90%86%E5%89%AA%E8%A3%81%E5%8F%82%E8%80%83)
  - [图片黑白图像上色](%E5%9B%BE%E7%89%87%E9%BB%91%E7%99%BD%E5%9B%BE%E5%83%8F%E4%B8%8A%E8%89%B2)
  - [视频黑白图像上色](%E8%A7%86%E9%A2%91%E9%BB%91%E7%99%BD%E5%9B%BE%E5%83%8F%E4%B8%8A%E8%89%B2)
  - [图片目标检测](%E5%9B%BE%E7%89%87%E7%9B%AE%E6%A0%87%E6%A3%80%E6%B5%8B)
  - [视频目标检测](%E8%A7%86%E9%A2%91%E7%9B%AE%E6%A0%87%E6%A3%80%E6%B5%8B)
  - [视频googlenet分类](%E8%A7%86%E9%A2%91googlenet%E5%88%86%E7%B1%BB)
  - [图片googlenet分类](%E5%9B%BE%E7%89%87googlenet%E5%88%86%E7%B1%BB)
- <details>
  <summary>常用操作指南</summary>

  - [AscendCL python开发效率提升（VSCode篇）](AscendCL%20python%E5%BC%80%E5%8F%91%E6%95%88%E7%8E%87%E6%8F%90%E5%8D%87%EF%BC%88VSCode%E7%AF%87%EF%BC%89)
  - [如何fork仓库并提交PR](%E5%A6%82%E4%BD%95fork%E4%BB%93%E5%BA%93%E5%B9%B6%E6%8F%90%E4%BA%A4PR)
  - [开发环境及运行环境安装汇总](%E5%BC%80%E5%8F%91%E7%8E%AF%E5%A2%83%E5%8F%8A%E8%BF%90%E8%A1%8C%E7%8E%AF%E5%A2%83%E5%AE%89%E8%A3%85%E6%B1%87%E6%80%BB)
  - [模型评估指南（基于Atlas200DK）](%E6%A8%A1%E5%9E%8B%E8%AF%84%E4%BC%B0%E6%8C%87%E5%8D%97%EF%BC%88%E5%9F%BA%E4%BA%8EAtlas200DK%EF%BC%89)
  - [pyACL端到端实践--分类实验（googlenet）](pyACL%E7%AB%AF%E5%88%B0%E7%AB%AF%E5%AE%9E%E8%B7%B5--%E5%88%86%E7%B1%BB%E5%AE%9E%E9%AA%8C%EF%BC%88googlenet%EF%BC%89)
- <details>
  <summary>Mindstudio运行样例指南</summary>

  - [Mindstudio运行图片样例](Mindstudio%E8%BF%90%E8%A1%8C%E5%9B%BE%E7%89%87%E6%A0%B7%E4%BE%8B)
  - [Mindstudio运行视频样例](Mindstudio%E8%BF%90%E8%A1%8C%E8%A7%86%E9%A2%91%E6%A0%B7%E4%BE%8B)
