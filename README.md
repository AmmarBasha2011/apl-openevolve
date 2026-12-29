Last updated: 2026-12-06

# مكتبة openevolve للغة APL

مكتبة openevolve للغة APL. كلمات عربية للغة APL تلف حزمة Python الحقيقية `openevolve`.

## التثبيت

```
عمار مكتبة تحميل openevolve
```

أو من داخل مشروعك:

```apl
استورد openevolve
```

## الاستخدام

المكتبة بتلف حزمة Python اسمها `openevolve`، فلازم تكون متسطبة:

```
pip install openevolve
```

## الكلمات اللي بتضيفها

**203 عنصراً عربياً** (الدوال: 187، الثوابت: 16).

| الكلمة | تقابل في Python | النوع |
|---|---|---|
| `وبينيفولف_إعداد_LLM_إعداد` | `openevolve.config.LLMConfig` | دالة |
| `وبينيفولف_إعداد_LLM_إعداد_حدّث_موديل_بارامس` | `openevolve.config.LLMConfig.update_model_params` | دالة |
| `وبينيفولف_إعداد_LLM_إعداد_ريبويلد_موديلس` | `openevolve.config.LLMConfig.rebuild_models` | دالة |
| `وبينيفولف_إعداد_LLM_موديل_إعداد` | `openevolve.config.LLMModelConfig` | دالة |
| `وبينيفولف_إعداد_إعداد` | `openevolve.config.Config` | دالة |
| `وبينيفولف_إعداد_إعداد_إلى_قاموس` | `openevolve.config.Config.to_dict` | دالة |
| `وبينيفولف_إعداد_إعداد_إلى_يامل` | `openevolve.config.Config.to_yaml` | دالة |
| `وبينيفولف_إعداد_إعداد_فاليدات_يفولوتيون_نمط` | `openevolve.config.Config.validate_evolution_mode` | دالة |
| `وبينيفولف_إعداد_إعداد_فروم_قاموس` | `openevolve.config.Config.from_dict` | دالة |
| `وبينيفولف_إعداد_إعداد_فروم_يامل` | `openevolve.config.Config.from_yaml` | دالة |
| `وبينيفولف_إعداد_برومبت_إعداد` | `openevolve.config.PromptConfig` | دالة |
| `وبينيفولف_إعداد_حمّل_إعداد` | `openevolve.config.load_config` | دالة |
| `وبينيفولف_إعداد_داتاباس_إعداد` | `openevolve.config.DatabaseConfig` | دالة |
| `وبينيفولف_إعداد_داتاباس_إعداد_فاليدات_يسلاند_ينيتيال_بروجرامس` | `openevolve.config.DatabaseConfig.validate_island_initial_programs` | دالة |
| `وبينيفولف_إعداد_يفالواتور_إعداد` | `openevolve.config.EvaluatorConfig` | دالة |
| `وبينيفولف_إعداد_يفولوتيون_تراك_إعداد` | `openevolve.config.EvolutionTraceConfig` | دالة |
| `وبينيفولف_ابي_شغّل_يفولوتيون` | `openevolve.api.run_evolution` | دالة |
| `وبينيفولف_ابي_يفولف_الجوريثم` | `openevolve.api.evolve_algorithm` | دالة |
| `وبينيفولف_ابي_يفولف_فونكتيون` | `openevolve.api.evolve_function` | دالة |
| `وبينيفولف_ابي_يفولف_كود` | `openevolve.api.evolve_code` | دالة |
| `وبينيفولف_ابي_يفولوتيون_نتيجة` | `openevolve.api.EvolutionResult` | دالة |
| `وبينيفولف_بروسيس_باراليل_بروسيس_باراليل_كونترولير` | `openevolve.process_parallel.ProcessParallelController` | دالة |
| `وبينيفولف_بروسيس_باراليل_بروسيس_باراليل_كونترولير_إيقاف` | `openevolve.process_parallel.ProcessParallelController.stop` | دالة |
| `وبينيفولف_بروسيس_باراليل_بروسيس_باراليل_كونترولير_بدء` | `openevolve.process_parallel.ProcessParallelController.start` | دالة |
| `وبينيفولف_بروسيس_باراليل_بروسيس_باراليل_كونترولير_ريكويست_شوتدون` | `openevolve.process_parallel.ProcessParallelController.request_shutdown` | دالة |
| `وبينيفولف_بروسيس_باراليل_بروسيس_باراليل_كونترولير_شغّل_يفولوتيون` | `openevolve.process_parallel.ProcessParallelController.run_evolution` | دالة |
| `وبينيفولف_بروسيس_باراليل_سيرياليزابل_نتيجة` | `openevolve.process_parallel.SerializableResult` | دالة |
| `وبينيفولف_برومبت_تيمبلاتيس_تيمبلات_ماناجير` | `openevolve.prompt.templates.TemplateManager` | دالة |
| `وبينيفولف_برومبت_تيمبلاتيس_تيمبلات_ماناجير_أضف_تيمبلات` | `openevolve.prompt.templates.TemplateManager.add_template` | دالة |
| `وبينيفولف_برومبت_تيمبلاتيس_تيمبلات_ماناجير_أضف_فراجمينت` | `openevolve.prompt.templates.TemplateManager.add_fragment` | دالة |
| `وبينيفولف_برومبت_تيمبلاتيس_تيمبلات_ماناجير_جلب_تيمبلات` | `openevolve.prompt.templates.TemplateManager.get_template` | دالة |
| `وبينيفولف_برومبت_تيمبلاتيس_تيمبلات_ماناجير_جلب_فراجمينت` | `openevolve.prompt.templates.TemplateManager.get_fragment` | دالة |
| `وبينيفولف_برومبت_سامبلير_برومبت_سامبلير` | `openevolve.prompt.sampler.PromptSampler` | دالة |
| `وبينيفولف_برومبت_سامبلير_برومبت_سامبلير_بويلد_برومبت` | `openevolve.prompt.sampler.PromptSampler.build_prompt` | دالة |
| `وبينيفولف_برومبت_سامبلير_برومبت_سامبلير_ضبط_تيمبلاتيس` | `openevolve.prompt.sampler.PromptSampler.set_templates` | دالة |
| `وبينيفولف_بوبولاتيون_ارتشيف_ديسيسيون` | `openevolve.population.ArchiveDecision` | دالة |
| `وبينيفولف_بوبولاتيون_بروجرام_حالة` | `openevolve.population.ProgramState` | دالة |
| `وبينيفولف_بوبولاتيون_بوبولاتيون_ستراتيجي` | `openevolve.population.PopulationStrategy` | دالة |
| `وبينيفولف_بوبولاتيون_بوبولاتيون_سنابشوت` | `openevolve.population.PopulationSnapshot` | دالة |
| `وبينيفولف_بوبولاتيون_ميجراتيون_موف` | `openevolve.population.MigrationMove` | دالة |
| `وبينيفولف_تيست_ريجيونال_يندبوينت_تيست_يندبوينت_ديتيكتيون` | `openevolve.test_regional_endpoint.test_endpoint_detection` | دالة |
| `وبينيفولف_داتاباس_بروجرام` | `openevolve.database.Program` | دالة |
| `وبينيفولف_داتاباس_بروجرام_إلى_قاموس` | `openevolve.database.Program.to_dict` | دالة |
| `وبينيفولف_داتاباس_بروجرام_داتاباس` | `openevolve.database.ProgramDatabase` | دالة |
| `وبينيفولف_داتاباس_بروجرام_داتاباس_أضف` | `openevolve.database.ProgramDatabase.add` | دالة |
| `وبينيفولف_داتاباس_بروجرام_داتاباس_التالي_يسلاند` | `openevolve.database.ProgramDatabase.next_island` | دالة |
| `وبينيفولف_داتاباس_بروجرام_داتاباس_جلب` | `openevolve.database.ProgramDatabase.get` | دالة |
| `وبينيفولف_داتاباس_بروجرام_داتاباس_جلب_ارتيفاكتس` | `openevolve.database.ProgramDatabase.get_artifacts` | دالة |
| `وبينيفولف_داتاباس_بروجرام_داتاباس_جلب_بيست_بروجرام` | `openevolve.database.ProgramDatabase.get_best_program` | دالة |
| `وبينيفولف_داتاباس_بروجرام_داتاباس_جلب_توب_بروجرامس` | `openevolve.database.ProgramDatabase.get_top_programs` | دالة |
| `وبينيفولف_داتاباس_بروجرام_داتاباس_جلب_يسلاند_إحصاءات` | `openevolve.database.ProgramDatabase.get_island_stats` | دالة |
| `وبينيفولف_داتاباس_بروجرام_داتاباس_حمّل` | `openevolve.database.ProgramDatabase.load` | دالة |
| `وبينيفولف_داتاباس_بروجرام_داتاباس_ساف` | `openevolve.database.ProgramDatabase.save` | دالة |
| `وبينيفولف_داتاباس_بروجرام_داتاباس_ستور_ارتيفاكتس` | `openevolve.database.ProgramDatabase.store_artifacts` | دالة |
| `وبينيفولف_داتاباس_بروجرام_داتاباس_سجل_برومبت` | `openevolve.database.ProgramDatabase.log_prompt` | دالة |
| `وبينيفولف_داتاباس_بروجرام_داتاباس_سجل_يسلاند_ستاتوس` | `openevolve.database.ProgramDatabase.log_island_status` | دالة |
| `وبينيفولف_داتاباس_بروجرام_داتاباس_شاولد_ميجرات` | `openevolve.database.ProgramDatabase.should_migrate` | دالة |
| `وبينيفولف_داتاباس_بروجرام_داتاباس_ضبط_كورينت_يسلاند` | `openevolve.database.ProgramDatabase.set_current_island` | دالة |
| `وبينيفولف_داتاباس_بروجرام_داتاباس_عينة` | `openevolve.database.ProgramDatabase.sample` | دالة |
| `وبينيفولف_داتاباس_بروجرام_داتاباس_عينة_فروم_يسلاند` | `openevolve.database.ProgramDatabase.sample_from_island` | دالة |
| `وبينيفولف_داتاباس_بروجرام_داتاباس_ميجرات_بروجرامس` | `openevolve.database.ProgramDatabase.migrate_programs` | دالة |
| `وبينيفولف_داتاباس_بروجرام_داتاباس_ينكريمينت_يسلاند_جينيراتيون` | `openevolve.database.ProgramDatabase.increment_island_generation` | دالة |
| `وبينيفولف_داتاباس_بروجرام_فروم_قاموس` | `openevolve.database.Program.from_dict` | دالة |
| `وبينيفولف_سيليكتيون_يسلاند_حالة` | `openevolve.selection.IslandState` | دالة |
| `وبينيفولف_سيليكتيون_يسلاند_سيليكتيون_كونتيكست` | `openevolve.selection.IslandSelectionContext` | دالة |
| `وبينيفولف_كلي_بارس_ارجس` | `openevolve.cli.parse_args` | دالة |
| `وبينيفولف_كلي_بارس_يفالواتور_ارجس` | `openevolve.cli.parse_evaluator_args` | دالة |
| `وبينيفولف_كلي_مين` | `openevolve.cli.main` | دالة |
| `وبينيفولف_كلي_مين_اسينك` | `openevolve.cli.main_async` | دالة |
| `وبينيفولف_كومبات_الفا_يفولف_فيسواليزاتيون_جلب_سكور` | `openevolve.compat.alpha_evolve.visualization.get_score` | دالة |
| `وبينيفولف_كومبات_الفا_يفولف_كلينت_الفا_يفولف_كلينت` | `openevolve.compat.alpha_evolve.client.AlphaEvolveClient` | دالة |
| `وبينيفولف_كومبات_الفا_يفولف_كلينت_الفا_يفولف_كلينت_جلب_الفا_يفولف_يكسبيريمينت` | `openevolve.compat.alpha_evolve.client.AlphaEvolveClient.get_alpha_evolve_experiment` | دالة |
| `وبينيفولف_كومبات_الفا_يفولف_كونترولير_شغّل_كونترولير_لوب` | `openevolve.compat.alpha_evolve.controller.run_controller_loop` | دالة |
| `وبينيفولف_كومبات_الفا_يفولف_موديلس_الفا_يفولف_بروجرام_يفالواتيون` | `openevolve.compat.alpha_evolve.models.AlphaEvolveProgramEvaluation` | دالة |
| `وبينيفولف_كومبات_الفا_يفولف_موديلس_الفا_يفولف_يفالواتيون_سكور` | `openevolve.compat.alpha_evolve.models.AlphaEvolveEvaluationScore` | دالة |
| `وبينيفولف_كومبات_الفا_يفولف_موديلس_الفا_يفولف_يفالواتيون_سكوريس` | `openevolve.compat.alpha_evolve.models.AlphaEvolveEvaluationScores` | دالة |
| `وبينيفولف_كومبات_الفا_يفولف_موديلس_الفا_يفولف_يفالواتيون_ينسيغت` | `openevolve.compat.alpha_evolve.models.AlphaEvolveEvaluationInsight` | دالة |
| `وبينيفولف_كومبات_الفا_يفولف_موديلس_الفا_يفولف_يفالواتيون_ينسيغتس` | `openevolve.compat.alpha_evolve.models.AlphaEvolveEvaluationInsights` | دالة |
| `وبينيفولف_كومبات_الفا_يفولف_يكسبيريمينت_الفا_يفولف_يكسبيريمينت` | `openevolve.compat.alpha_evolve.experiment.AlphaEvolveExperiment` | دالة |
| `وبينيفولف_كومبات_الفا_يفولف_يكسبيريمينت_الفا_يفولف_يكسبيريمينت_إنشاء_يكسبيريمينت` | `openevolve.compat.alpha_evolve.experiment.AlphaEvolveExperiment.create_experiment` | دالة |
| `وبينيفولف_كومبات_الفا_يفولف_يكسبيريمينت_الفا_يفولف_يكسبيريمينت_إنشاء_ينيتيال_بروجرام` | `openevolve.compat.alpha_evolve.experiment.AlphaEvolveExperiment.create_initial_program` | دالة |
| `وبينيفولف_كومبات_الفا_يفولف_يكسبيريمينت_الفا_يفولف_يكسبيريمينت_بدء_يكسبيريمينت` | `openevolve.compat.alpha_evolve.experiment.AlphaEvolveExperiment.start_experiment` | دالة |
| `وبينيفولف_كومبات_الفا_يفولف_يكسبيريمينت_الفا_يفولف_يكسبيريمينت_قائمة_بروجرامس` | `openevolve.compat.alpha_evolve.experiment.AlphaEvolveExperiment.list_programs` | دالة |
| `وبينيفولف_كومبات_الفا_يفولف_يمبورتس_حمّل_يفالواتور` | `openevolve.compat.alpha_evolve.imports.load_evaluator` | دالة |
| `وبينيفولف_كومبات_الفا_يفولف_يمبورتس_لوكال_يمبورتس` | `openevolve.compat.alpha_evolve.imports.local_imports` | دالة |
| `وبينيفولف_كومبات_الفايفولف_إعداد_فروم_الفايفولف` | `openevolve.compat.alphaevolve.config_from_alphaevolve` | دالة |
| `وبينيفولف_كومبات_الفايفولف_ادابت_يفالواتور` | `openevolve.compat.alphaevolve.adapt_evaluator` | دالة |
| `وبينيفولف_كومبات_الفايفولف_اعكس_ادابت_وبينيفولف_يفالواتور` | `openevolve.compat.alphaevolve_reverse.adapt_openevolve_evaluator` | دالة |
| `وبينيفولف_كومبات_الفايفولف_بوندل_مين` | `openevolve.compat.alphaevolve_bundle.main` | دالة |
| `وبينيفولف_كومبات_الفايفولف_بوندل_يكسبورت_إلى_الفايفولف` | `openevolve.compat.alphaevolve_bundle.export_to_alphaevolve` | دالة |
| `وبينيفولف_كومبات_الفايفولف_لاونتش_مين` | `openevolve.compat.alphaevolve_launch.main` | دالة |
| `وبينيفولف_كومبات_الفايفولف_يكسبورت_إعداد_إلى_الفايفولف` | `openevolve.compat.alphaevolve_export.config_to_alphaevolve` | دالة |
| `وبينيفولف_كومبات_الفايفولف_ينف_إعداد_فروم_الفايفولف_ينف` | `openevolve.compat.alphaevolve_env.config_from_alphaevolve_env` | دالة |
| `وبينيفولف_كونترولير_افتح_يفولف` | `openevolve.controller.OpenEvolve` | دالة |
| `وبينيفولف_كونترولير_افتح_يفولف_شغّل` | `openevolve.controller.OpenEvolve.run` | دالة |
| `وبينيفولف_كونترولير_يفولوتيون_فيليد_خطأ` | `openevolve.controller.EvolutionFailedError` | دالة |
| `وبينيفولف_كويفولوتيون_بوبولاتيون` | `openevolve.coevolution.Population` | دالة |
| `وبينيفولف_كويفولوتيون_شغّل_كويفولوتيون` | `openevolve.coevolution.run_coevolution` | دالة |
| `وبينيفولف_كويفولوتيون_كويفولوتيون_نتيجة` | `openevolve.coevolution.CoevolutionResult` | دالة |
| `وبينيفولف_كويفولوتيون_وبونينت` | `openevolve.coevolution.Opponent` | دالة |
| `وبينيفولف_لم_أساس_LLM_ينتيرفاك` | `openevolve.llm.base.LLMInterface` | دالة |
| `وبينيفولف_لم_أساس_LLM_ينتيرفاك_جينيرات` | `openevolve.llm.base.LLMInterface.generate` | دالة |
| `وبينيفولف_لم_أساس_LLM_ينتيرفاك_جينيرات_ويث_كونتيكست` | `openevolve.llm.base.LLMInterface.generate_with_context` | دالة |
| `وبينيفولف_لم_كلاود_كود_كلاود_كود_LLM` | `openevolve.llm.claude_code.ClaudeCodeLLM` | دالة |
| `وبينيفولف_لم_كلاود_كود_كلاود_كود_LLM_جينيرات` | `openevolve.llm.claude_code.ClaudeCodeLLM.generate` | دالة |
| `وبينيفولف_لم_كلاود_كود_كلاود_كود_LLM_جينيرات_ويث_كونتيكست` | `openevolve.llm.claude_code.ClaudeCodeLLM.generate_with_context` | دالة |
| `وبينيفولف_لم_كلاود_كود_ينيت_كلاود_كود_كلينت` | `openevolve.llm.claude_code.init_claude_code_client` | دالة |
| `وبينيفولف_لم_كوبيلوت_كلي_كوبيلوت_كليلم` | `openevolve.llm.copilot_cli.CopilotCLILLM` | دالة |
| `وبينيفولف_لم_كوبيلوت_كلي_كوبيلوت_كليلم_جينيرات` | `openevolve.llm.copilot_cli.CopilotCLILLM.generate` | دالة |
| `وبينيفولف_لم_كوبيلوت_كلي_كوبيلوت_كليلم_جينيرات_ويث_كونتيكست` | `openevolve.llm.copilot_cli.CopilotCLILLM.generate_with_context` | دالة |
| `وبينيفولف_لم_كوبيلوت_كلي_ينيت_كوبيلوت_كلي_كلينت` | `openevolve.llm.copilot_cli.init_copilot_cli_client` | دالة |
| `وبينيفولف_لم_كوديكس_اب_سيرفير_كوديكس_اب_سيرفير_LLM` | `openevolve.llm.codex_app_server.CodexAppServerLLM` | دالة |
| `وبينيفولف_لم_كوديكس_اب_سيرفير_كوديكس_اب_سيرفير_LLM_جينيرات` | `openevolve.llm.codex_app_server.CodexAppServerLLM.generate` | دالة |
| `وبينيفولف_لم_كوديكس_اب_سيرفير_كوديكس_اب_سيرفير_LLM_جينيرات_ويث_كونتيكست` | `openevolve.llm.codex_app_server.CodexAppServerLLM.generate_with_context` | دالة |
| `وبينيفولف_لم_كوديكس_اب_سيرفير_كوديكس_اوث_خطأ` | `openevolve.llm.codex_app_server.CodexAuthError` | دالة |
| `وبينيفولف_لم_كوديكس_اب_سيرفير_ينيت_كوديكس_اب_سيرفير_كلينت` | `openevolve.llm.codex_app_server.init_codex_app_server_client` | دالة |
| `وبينيفولف_لم_وبيني_افتح_AILLM` | `openevolve.llm.openai.OpenAILLM` | دالة |
| `وبينيفولف_لم_وبيني_افتح_AILLM_جينيرات` | `openevolve.llm.openai.OpenAILLM.generate` | دالة |
| `وبينيفولف_لم_وبيني_افتح_AILLM_جينيرات_ويث_كونتيكست` | `openevolve.llm.openai.OpenAILLM.generate_with_context` | دالة |
| `وبينيفولف_لم_ينسيمبل_LLM_ينسيمبل` | `openevolve.llm.ensemble.LLMEnsemble` | دالة |
| `وبينيفولف_لم_ينسيمبل_LLM_ينسيمبل_باراليل_جينيرات` | `openevolve.llm.ensemble.LLMEnsemble.parallel_generate` | دالة |
| `وبينيفولف_لم_ينسيمبل_LLM_ينسيمبل_جينيرات` | `openevolve.llm.ensemble.LLMEnsemble.generate` | دالة |
| `وبينيفولف_لم_ينسيمبل_LLM_ينسيمبل_جينيرات_كل_ويث_كونتيكست` | `openevolve.llm.ensemble.LLMEnsemble.generate_all_with_context` | دالة |
| `وبينيفولف_لم_ينسيمبل_LLM_ينسيمبل_جينيرات_مولتيبل` | `openevolve.llm.ensemble.LLMEnsemble.generate_multiple` | دالة |
| `وبينيفولف_لم_ينسيمبل_LLM_ينسيمبل_جينيرات_ويث_كونتيكست` | `openevolve.llm.ensemble.LLMEnsemble.generate_with_context` | دالة |
| `وبينيفولف_لم_ينسيمبل_LLM_ينسيمبل_ريسيد` | `openevolve.llm.ensemble.LLMEnsemble.reseed` | دالة |
| `وبينيفولف_وتيلس_اسينك_وتيلس_إعادة_محاولة_اسينك` | `openevolve.utils.async_utils.retry_async` | دالة |
| `وبينيفولف_وتيلس_اسينك_وتيلس_تاسك_بول` | `openevolve.utils.async_utils.TaskPool` | دالة |
| `وبينيفولف_وتيلس_اسينك_وتيلس_تاسك_بول_إنشاء_تاسك` | `openevolve.utils.async_utils.TaskPool.create_task` | دالة |
| `وبينيفولف_وتيلس_اسينك_وتيلس_تاسك_بول_انتظار_كل` | `openevolve.utils.async_utils.TaskPool.wait_all` | دالة |
| `وبينيفولف_وتيلس_اسينك_وتيلس_تاسك_بول_شغّل` | `openevolve.utils.async_utils.TaskPool.run` | دالة |
| `وبينيفولف_وتيلس_اسينك_وتيلس_تاسك_بول_كانسيل_كل` | `openevolve.utils.async_utils.TaskPool.cancel_all` | دالة |
| `وبينيفولف_وتيلس_اسينك_وتيلس_جاثير_ويث_كونكورينسي` | `openevolve.utils.async_utils.gather_with_concurrency` | دالة |
| `وبينيفولف_وتيلس_اسينك_وتيلس_شغّل_تزامن_ويث_مهلة` | `openevolve.utils.async_utils.run_sync_with_timeout` | دالة |
| `وبينيفولف_وتيلس_اسينك_وتيلس_شغّل_ويث_مهلة` | `openevolve.utils.async_utils.run_with_timeout` | دالة |
| `وبينيفولف_وتيلس_اسينك_وتيلس_شغّل_ين_يكسيكوتور` | `openevolve.utils.async_utils.run_in_executor` | دالة |
| `وبينيفولف_وتيلس_تراك_يكسبورت_وتيلس_ألحق_تراك_جسونل` | `openevolve.utils.trace_export_utils.append_trace_jsonl` | دالة |
| `وبينيفولف_وتيلس_تراك_يكسبورت_وتيلس_حمّل_تراسيس` | `openevolve.utils.trace_export_utils.load_traces` | دالة |
| `وبينيفولف_وتيلس_تراك_يكسبورت_وتيلس_حمّل_تراسيس_جسون` | `openevolve.utils.trace_export_utils.load_traces_json` | دالة |
| `وبينيفولف_وتيلس_تراك_يكسبورت_وتيلس_حمّل_تراسيس_جسونل` | `openevolve.utils.trace_export_utils.load_traces_jsonl` | دالة |
| `وبينيفولف_وتيلس_تراك_يكسبورت_وتيلس_حمّل_تراسيس_هدف_5` | `openevolve.utils.trace_export_utils.load_traces_hdf5` | دالة |
| `وبينيفولف_وتيلس_تراك_يكسبورت_وتيلس_يكسبورت_تراسيس` | `openevolve.utils.trace_export_utils.export_traces` | دالة |
| `وبينيفولف_وتيلس_تراك_يكسبورت_وتيلس_يكسبورت_تراسيس_جسون` | `openevolve.utils.trace_export_utils.export_traces_json` | دالة |
| `وبينيفولف_وتيلس_تراك_يكسبورت_وتيلس_يكسبورت_تراسيس_جسونل` | `openevolve.utils.trace_export_utils.export_traces_jsonl` | دالة |
| `وبينيفولف_وتيلس_تراك_يكسبورت_وتيلس_يكسبورت_تراسيس_هدف_5` | `openevolve.utils.trace_export_utils.export_traces_hdf5` | دالة |
| `وبينيفولف_وتيلس_تسجيل_وتيلس_لوجير_بريفيكس_صفّي` | `openevolve.utils.logging_utils.LoggerPrefixFilter` | دالة |
| `وبينيفولف_وتيلس_تسجيل_وتيلس_لوجير_بريفيكس_صفّي_صفّي` | `openevolve.utils.logging_utils.LoggerPrefixFilter.filter` | دالة |
| `وبينيفولف_وتيلس_فورمات_وتيلس_فورمات_ميتريكس_ساف` | `openevolve.utils.format_utils.format_metrics_safe` | دالة |
| `وبينيفولف_وتيلس_فورمات_وتيلس_فورمات_يمبروفيمينت_ساف` | `openevolve.utils.format_utils.format_improvement_safe` | دالة |
| `وبينيفولف_وتيلس_كود_وتيلس_ابلي_ديف` | `openevolve.utils.code_utils.apply_diff` | دالة |
| `وبينيفولف_وتيلس_كود_وتيلس_ابلي_ديف_بلوكس` | `openevolve.utils.code_utils.apply_diff_blocks` | دالة |
| `وبينيفولف_وتيلس_كود_وتيلس_بارس_فول_ريوريت` | `openevolve.utils.code_utils.parse_full_rewrite` | دالة |
| `وبينيفولف_وتيلس_كود_وتيلس_بارس_يفولف_بلوكس` | `openevolve.utils.code_utils.parse_evolve_blocks` | دالة |
| `وبينيفولف_وتيلس_كود_وتيلس_فورمات_ديف_سوماري` | `openevolve.utils.code_utils.format_diff_summary` | دالة |
| `وبينيفولف_وتيلس_كود_وتيلس_قسّم_ديفس_حسب_تارجيت` | `openevolve.utils.code_utils.split_diffs_by_target` | دالة |
| `وبينيفولف_وتيلس_كود_وتيلس_كالكولات_يديت_ديستانك` | `openevolve.utils.code_utils.calculate_edit_distance` | دالة |
| `وبينيفولف_وتيلس_كود_وتيلس_يكستراكت_ديفس` | `openevolve.utils.code_utils.extract_diffs` | دالة |
| `وبينيفولف_وتيلس_كود_وتيلس_يكستراكت_كود_لانجواج` | `openevolve.utils.code_utils.extract_code_language` | دالة |
| `وبينيفولف_وتيلس_كود_وتيلس_ينفورك_يفولف_بلوكس` | `openevolve.utils.code_utils.enforce_evolve_blocks` | دالة |
| `وبينيفولف_وتيلس_ميتريكس_وتيلس_جلب_فيتنيس_سكور` | `openevolve.utils.metrics_utils.get_fitness_score` | دالة |
| `وبينيفولف_وتيلس_ميتريكس_وتيلس_ساف_نوميريك_متوسط` | `openevolve.utils.metrics_utils.safe_numeric_average` | دالة |
| `وبينيفولف_وتيلس_ميتريكس_وتيلس_ساف_نوميريك_مجموع` | `openevolve.utils.metrics_utils.safe_numeric_sum` | دالة |
| `وبينيفولف_وتيلس_ميتريكس_وتيلس_فورمات_فيتور_كورديناتيس` | `openevolve.utils.metrics_utils.format_feature_coordinates` | دالة |
| `وبينيفولف_يفالواتور_يفالواتور` | `openevolve.evaluator.Evaluator` | دالة |
| `وبينيفولف_يفالواتور_يفالواتور_جلب_بيندينج_ارتيفاكتس` | `openevolve.evaluator.Evaluator.get_pending_artifacts` | دالة |
| `وبينيفولف_يفالواتور_يفالواتور_يفالوات_بروجرام` | `openevolve.evaluator.Evaluator.evaluate_program` | دالة |
| `وبينيفولف_يفالواتور_يفالواتور_يفالوات_مولتيبل` | `openevolve.evaluator.Evaluator.evaluate_multiple` | دالة |
| `وبينيفولف_يفالواتيون_نتيجة_يفالواتيون_نتيجة` | `openevolve.evaluation_result.EvaluationResult` | دالة |
| `وبينيفولف_يفالواتيون_نتيجة_يفالواتيون_نتيجة_إلى_قاموس` | `openevolve.evaluation_result.EvaluationResult.to_dict` | دالة |
| `وبينيفولف_يفالواتيون_نتيجة_يفالواتيون_نتيجة_جلب_إجمالي_ارتيفاكت_حجم` | `openevolve.evaluation_result.EvaluationResult.get_total_artifact_size` | دالة |
| `وبينيفولف_يفالواتيون_نتيجة_يفالواتيون_نتيجة_جلب_ارتيفاكت_حجم` | `openevolve.evaluation_result.EvaluationResult.get_artifact_size` | دالة |
| `وبينيفولف_يفالواتيون_نتيجة_يفالواتيون_نتيجة_جلب_ارتيفاكت_مفاتيح` | `openevolve.evaluation_result.EvaluationResult.get_artifact_keys` | دالة |
| `وبينيفولف_يفالواتيون_نتيجة_يفالواتيون_نتيجة_فروم_قاموس` | `openevolve.evaluation_result.EvaluationResult.from_dict` | دالة |
| `وبينيفولف_يفالواتيون_نتيجة_يفالواتيون_نتيجة_يملك_ارتيفاكتس` | `openevolve.evaluation_result.EvaluationResult.has_artifacts` | دالة |
| `وبينيفولف_يفولوتيون_تراك_يفولوتيون_تراسير` | `openevolve.evolution_trace.EvolutionTracer` | دالة |
| `وبينيفولف_يفولوتيون_تراك_يفولوتيون_تراسير_أغلق` | `openevolve.evolution_trace.EvolutionTracer.close` | دالة |
| `وبينيفولف_يفولوتيون_تراك_يفولوتيون_تراسير_جلب_إحصاءات` | `openevolve.evolution_trace.EvolutionTracer.get_statistics` | دالة |
| `وبينيفولف_يفولوتيون_تراك_يفولوتيون_تراسير_سجل_تراك` | `openevolve.evolution_trace.EvolutionTracer.log_trace` | دالة |
| `وبينيفولف_يفولوتيون_تراك_يفولوتيون_تراسير_سجل_فيلور` | `openevolve.evolution_trace.EvolutionTracer.log_failure` | دالة |
| `وبينيفولف_يفولوتيون_تراك_يفولوتيون_تراسير_فلوش` | `openevolve.evolution_trace.EvolutionTracer.flush` | دالة |
| `وبينيفولف_يفولوتيون_تراك_يفولوتيون_تراك` | `openevolve.evolution_trace.EvolutionTrace` | دالة |
| `وبينيفولف_يفولوتيون_تراك_يفولوتيون_تراك_إلى_قاموس` | `openevolve.evolution_trace.EvolutionTrace.to_dict` | دالة |
| `وبينيفولف_يفولوتيون_تراك_يفولوتيون_تراك_كالكولات_يمبروفيمينت` | `openevolve.evolution_trace.EvolutionTrace.calculate_improvement` | دالة |
| `وبينيفولف_يفولوتيون_تراك_يكستراكت_فول_لينيج_تراسيس` | `openevolve.evolution_trace.extract_full_lineage_traces` | دالة |
| `وبينيفولف_يفولوتيون_تراك_يكستراكت_يفولوتيون_تراك_فروم_تشيكبوينت` | `openevolve.evolution_trace.extract_evolution_trace_from_checkpoint` | دالة |
| `وبينيفولف_يمبيدينج_يمبيدينج_كلينت` | `openevolve.embedding.EmbeddingClient` | دالة |
| `وبينيفولف_يمبيدينج_يمبيدينج_كلينت_جلب_يمبيدينج` | `openevolve.embedding.EmbeddingClient.get_embedding` | دالة |
| `وبينيفولف_إعداد_TYPE_تشيكينج` | `openevolve.config.TYPE_CHECKING` | ثابت |
| `وبينيفولف_بروسيس_باراليل_يفولوتيون_MODE_DIFF` | `openevolve.process_parallel.EVOLUTION_MODE_DIFF` | ثابت |
| `وبينيفولف_بروسيس_باراليل_يفولوتيون_MODE_FULL_ريوريت` | `openevolve.process_parallel.EVOLUTION_MODE_FULL_REWRITE` | ثابت |
| `وبينيفولف_برومبت_تيمبلاتيس_BASE_سيستيم_تيمبلات` | `openevolve.prompt.templates.BASE_SYSTEM_TEMPLATE` | ثابت |
| `وبينيفولف_برومبت_تيمبلاتيس_BASE_يفالواتور_سيستيم_تيمبلات` | `openevolve.prompt.templates.BASE_EVALUATOR_SYSTEM_TEMPLATE` | ثابت |
| `وبينيفولف_برومبت_تيمبلاتيس_DIFF_USER_تيمبلات` | `openevolve.prompt.templates.DIFF_USER_TEMPLATE` | ثابت |
| `وبينيفولف_برومبت_تيمبلاتيس_FULL_ريوريت_USER_تيمبلات` | `openevolve.prompt.templates.FULL_REWRITE_USER_TEMPLATE` | ثابت |
| `وبينيفولف_برومبت_تيمبلاتيس_TOP_بروجرام_تيمبلات` | `openevolve.prompt.templates.TOP_PROGRAM_TEMPLATE` | ثابت |
| `وبينيفولف_برومبت_تيمبلاتيس_بريفياوس_محاولة_تيمبلات` | `openevolve.prompt.templates.PREVIOUS_ATTEMPT_TEMPLATE` | ثابت |
| `وبينيفولف_برومبت_تيمبلاتيس_يفالواتيون_تيمبلات` | `openevolve.prompt.templates.EVALUATION_TEMPLATE` | ثابت |
| `وبينيفولف_برومبت_تيمبلاتيس_يفولوتيون_هيستوري_تيمبلات` | `openevolve.prompt.templates.EVOLUTION_HISTORY_TEMPLATE` | ثابت |
| `وبينيفولف_برومبت_تيمبلاتيس_ينسبيراتيون_بروجرام_تيمبلات` | `openevolve.prompt.templates.INSPIRATION_PROGRAM_TEMPLATE` | ثابت |
| `وبينيفولف_برومبت_تيمبلاتيس_ينسبيراتيونس_سيكتيون_تيمبلات` | `openevolve.prompt.templates.INSPIRATIONS_SECTION_TEMPLATE` | ثابت |
| `وبينيفولف_نوفيلتي_جودج_نوفيلتي_USER_MSG` | `openevolve.novelty_judge.NOVELTY_USER_MSG` | ثابت |
| `وبينيفولف_نوفيلتي_جودج_نوفيلتي_سيستيم_MSG` | `openevolve.novelty_judge.NOVELTY_SYSTEM_MSG` | ثابت |
| `وبينيفولف_يمبيدينج_M` | `openevolve.embedding.M` | ثابت |
