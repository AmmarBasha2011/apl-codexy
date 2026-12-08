# مكتبة codexy للغة APL

مكتبة codexy للغة APL. كلمات عربية للغة APL تلف حزمة Python الحقيقية `codexy`.

## التثبيت

```
عمار مكتبة تحميل codexy
```

أو من داخل مشروعك:

```apl
استورد codexy
```

## الاستخدام

المكتبة بتلف حزمة Python اسمها `codexy`، فلازم تكون متسطبة:

```
pip install codexy
```

## الكلمات اللي بتضيفها

**235 عنصراً عربياً** (الدوال: 182، الثوابت: 53).

| الكلمة | تقابل في Python | النوع |
|---|---|---|
| `كوديكسي_إعداد_اب_إعداد` | `codexy.config.AppConfig` | دالة |
| `كوديكسي_إعداد_حمّل_إعداد` | `codexy.config.load_config` | دالة |
| `كوديكسي_إعداد_ساف_إعداد` | `codexy.config.save_config` | دالة |
| `كوديكسي_إعداد_ستوريد_إعداد` | `codexy.config.StoredConfig` | دالة |
| `كوديكسي_إعداد_ميموري_إعداد` | `codexy.config.MemoryConfig` | دالة |
| `كوديكسي_إعداد_هيستوري_إعداد` | `codexy.config.HistoryConfig` | دالة |
| `كوديكسي_ابروفالس_أضف_إلى_دائماً_ابروفيد` | `codexy.approvals.add_to_always_approved` | دالة |
| `كوديكسي_ابروفالس_ابروفال_نمط` | `codexy.approvals.ApprovalMode` | دالة |
| `كوديكسي_ابروفالس_امسح_سيسيون_ابروفالس` | `codexy.approvals.clear_session_approvals` | دالة |
| `كوديكسي_ابروفالس_سافيتي_اسيسمينت_نتيجة` | `codexy.approvals.SafetyAssessmentResult` | دالة |
| `كوديكسي_ابروفالس_كان_اوتو_ابروف` | `codexy.approvals.can_auto_approve` | دالة |
| `كوديكسي_ابروفالس_هل_ساف_ريدونلي_كوماند` | `codexy.approvals.is_safe_readonly_command` | دالة |
| `كوديكسي_تولس_ابلي_باتش_تول_أضف_وب` | `codexy.tools.apply_patch_tool.AddOp` | دالة |
| `كوديكسي_تولس_ابلي_باتش_تول_ابلي_باتش` | `codexy.tools.apply_patch_tool.apply_patch` | دالة |
| `كوديكسي_تولس_ابلي_باتش_تول_احذف_وب` | `codexy.tools.apply_patch_tool.DeleteOp` | دالة |
| `كوديكسي_تولس_ابلي_باتش_تول_بارس_تراديتيونال_باتش_سيكتيون` | `codexy.tools.apply_patch_tool.parse_traditional_patch_section` | دالة |
| `كوديكسي_تولس_ابلي_باتش_تول_بارس_ينهانسيد_باتش_سيكتيون` | `codexy.tools.apply_patch_tool.parse_enhanced_patch_section` | دالة |
| `كوديكسي_تولس_ابلي_باتش_تول_بارس_ينهانسيد_عند_بلوك` | `codexy.tools.apply_patch_tool.parse_enhanced_at_block` | دالة |
| `كوديكسي_تولس_ابلي_باتش_تول_بارس_ينهانسيد_عند_بلوك_إلى_مقطع` | `codexy.tools.apply_patch_tool.parse_enhanced_at_block_to_chunk` | دالة |
| `كوديكسي_تولس_ابلي_باتش_تول_جد_كونتيكست_كور` | `codexy.tools.apply_patch_tool.find_context_core` | دالة |
| `كوديكسي_تولس_ابلي_باتش_تول_جد_كونتيكست_ويث_يوف_هاندلينج` | `codexy.tools.apply_patch_tool.find_context_with_eof_handling` | دالة |
| `كوديكسي_تولس_ابلي_باتش_تول_حدّث_وب` | `codexy.tools.apply_patch_tool.UpdateOp` | دالة |
| `كوديكسي_تولس_ابلي_باتش_تول_ديكود_يسكاب_سيكوينسيس` | `codexy.tools.apply_patch_tool.decode_escape_sequences` | دالة |
| `كوديكسي_تولس_ابلي_باتش_تول_مقطع` | `codexy.tools.apply_patch_tool.Chunk` | دالة |
| `كوديكسي_تولس_ابلي_باتش_تول_نورماليز_نص_فور_ماتشينج` | `codexy.tools.apply_patch_tool.normalize_text_for_matching` | دالة |
| `كوديكسي_تولس_ملف_تولس_اقرأ_ملف_تول` | `codexy.tools.file_tools.read_file_tool` | دالة |
| `كوديكسي_تولس_ملف_تولس_اكتب_إلى_ملف_تول` | `codexy.tools.file_tools.write_to_file_tool` | دالة |
| `كوديكسي_تولس_ملف_تولس_قائمة_فيليس_تول` | `codexy.tools.file_tools.list_files_tool` | دالة |
| `كوديكسي_تولس_ملف_تولس_كوليكت_جيتيجنور_باتيرنس` | `codexy.tools.file_tools.collect_gitignore_patterns` | دالة |
| `كوديكسي_توي_اب_كوديكس_توي_اب` | `codexy.tui.app.CodexTuiApp` | دالة |
| `كوديكسي_توي_اب_كوديكس_توي_اب_اكتيون_شو_ابروفال_وفيرلي` | `codexy.tui.app.CodexTuiApp.action_show_approval_overlay` | دالة |
| `كوديكسي_توي_اب_كوديكس_توي_اب_اكتيون_شو_موديل_وفيرلي` | `codexy.tui.app.CodexTuiApp.action_show_model_overlay` | دالة |
| `كوديكسي_توي_اب_كوديكس_توي_اب_اكتيون_شو_هيستوري_وفيرلي` | `codexy.tui.app.CodexTuiApp.action_show_history_overlay` | دالة |
| `كوديكسي_توي_اب_كوديكس_توي_اب_اكتيون_شو_هيلب_وفيرلي` | `codexy.tui.app.CodexTuiApp.action_show_help_overlay` | دالة |
| `كوديكسي_توي_اب_كوديكس_توي_اب_اكتيون_ميب_كانسيل_ور_أغلق` | `codexy.tui.app.CodexTuiApp.action_maybe_cancel_or_close` | دالة |
| `كوديكسي_توي_اب_كوديكس_توي_اب_بروسيس_التالي_تول_استدعاء` | `codexy.tui.app.CodexTuiApp.process_next_tool_call` | دالة |
| `كوديكسي_توي_اب_كوديكس_توي_اب_بروسيس_ينبوت` | `codexy.tui.app.CodexTuiApp.process_input` | دالة |
| `كوديكسي_توي_اب_كوديكس_توي_اب_حمّل_افيلابل_موديلس` | `codexy.tui.app.CodexTuiApp.load_available_models` | دالة |
| `كوديكسي_توي_اب_كوديكس_توي_اب_شغّل_حدّث_تشيك` | `codexy.tui.app.CodexTuiApp.run_update_check` | دالة |
| `كوديكسي_توي_اب_كوديكس_توي_اب_عند_ابروفال_نمط_وفيرلي_ابروفال_نمط_سيليكتيد` | `codexy.tui.app.CodexTuiApp.on_approval_mode_overlay_approval_mode_selected` | دالة |
| `كوديكسي_توي_اب_كوديكس_توي_اب_عند_ابروفال_نمط_وفيرلي_يكسيت_ابروفال_وفيرلي` | `codexy.tui.app.CodexTuiApp.on_approval_mode_overlay_exit_approval_overlay` | دالة |
| `كوديكسي_توي_اب_كوديكس_توي_اب_عند_تشات_ينبوت_اري_سوبميت` | `codexy.tui.app.CodexTuiApp.on_chat_input_area_submit` | دالة |
| `كوديكسي_توي_اب_كوديكس_توي_اب_عند_كوماند_ريفيو_ويدجيت_ريفيو_نتيجة` | `codexy.tui.app.CodexTuiApp.on_command_review_widget_review_result` | دالة |
| `كوديكسي_توي_اب_كوديكس_توي_اب_عند_ماونت` | `codexy.tui.app.CodexTuiApp.on_mount` | دالة |
| `كوديكسي_توي_اب_كوديكس_توي_اب_عند_موديل_وفيرلي_سيليكتيد` | `codexy.tui.app.CodexTuiApp.on_model_overlay_selected` | دالة |
| `كوديكسي_توي_اب_كوديكس_توي_اب_عند_موديل_وفيرلي_يكسيت` | `codexy.tui.app.CodexTuiApp.on_model_overlay_exit` | دالة |
| `كوديكسي_توي_اب_كوديكس_توي_اب_عند_هيستوري_وفيرلي_سيليكت_هيستوري` | `codexy.tui.app.CodexTuiApp.on_history_overlay_select_history` | دالة |
| `كوديكسي_توي_اب_كوديكس_توي_اب_عند_هيستوري_وفيرلي_يكسيت_هيستوري` | `codexy.tui.app.CodexTuiApp.on_history_overlay_exit_history` | دالة |
| `كوديكسي_توي_اب_كوديكس_توي_اب_عند_هيلب_وفيرلي_يكسيت_هيلب` | `codexy.tui.app.CodexTuiApp.on_help_overlay_exit_help` | دالة |
| `كوديكسي_توي_اب_كوديكس_توي_اب_كومبوس` | `codexy.tui.app.CodexTuiApp.compose` | دالة |
| `كوديكسي_توي_اب_كوديكس_توي_اب_هاندل_اجينت_تدفق` | `codexy.tui.app.CodexTuiApp.handle_agent_stream` | دالة |
| `كوديكسي_توي_اب_كوديكس_توي_اب_واتش_ابروفال_نمط` | `codexy.tui.app.CodexTuiApp.watch_approval_mode` | دالة |
| `كوديكسي_توي_اب_كوديكس_توي_اب_واتش_شو_ابروفال_وفيرلي` | `codexy.tui.app.CodexTuiApp.watch_show_approval_overlay` | دالة |
| `كوديكسي_توي_اب_كوديكس_توي_اب_واتش_شو_كوماند_ريفيو` | `codexy.tui.app.CodexTuiApp.watch_show_command_review` | دالة |
| `كوديكسي_توي_اب_كوديكس_توي_اب_واتش_شو_موديل_وفيرلي` | `codexy.tui.app.CodexTuiApp.watch_show_model_overlay` | دالة |
| `كوديكسي_توي_اب_كوديكس_توي_اب_واتش_شو_هيستوري_وفيرلي` | `codexy.tui.app.CodexTuiApp.watch_show_history_overlay` | دالة |
| `كوديكسي_توي_اب_كوديكس_توي_اب_واتش_شو_هيلب_وفيرلي` | `codexy.tui.app.CodexTuiApp.watch_show_help_overlay` | دالة |
| `كوديكسي_توي_اب_كوديكس_توي_اب_واتش_كورينت_موديل` | `codexy.tui.app.CodexTuiApp.watch_current_model` | دالة |
| `كوديكسي_توي_اب_كوديكس_توي_اب_واتش_هل_لودينج` | `codexy.tui.app.CodexTuiApp.watch_is_loading` | دالة |
| `كوديكسي_توي_اب_كوديكس_توي_اب_يكسيكوت_تول` | `codexy.tui.app.CodexTuiApp.execute_tool` | دالة |
| `كوديكسي_توي_ويدجيتس_تشات_ثينكينج_ينديكاتور_ثينكينج_ينديكاتور` | `codexy.tui.widgets.chat.thinking_indicator.ThinkingIndicator` | دالة |
| `كوديكسي_توي_ويدجيتس_تشات_ثينكينج_ينديكاتور_ثينكينج_ينديكاتور_حدّث_دوتس` | `codexy.tui.widgets.chat.thinking_indicator.ThinkingIndicator.update_dots` | دالة |
| `كوديكسي_توي_ويدجيتس_تشات_ثينكينج_ينديكاتور_ثينكينج_ينديكاتور_حدّث_ديسبلي` | `codexy.tui.widgets.chat.thinking_indicator.ThinkingIndicator.update_display` | دالة |
| `كوديكسي_توي_ويدجيتس_تشات_ثينكينج_ينديكاتور_ثينكينج_ينديكاتور_ضبط_ثينكينج_ثوانٍ` | `codexy.tui.widgets.chat.thinking_indicator.ThinkingIndicator.set_thinking_seconds` | دالة |
| `كوديكسي_توي_ويدجيتس_تشات_ثينكينج_ينديكاتور_ثينكينج_ينديكاتور_عند_ماونت` | `codexy.tui.widgets.chat.thinking_indicator.ThinkingIndicator.on_mount` | دالة |
| `كوديكسي_توي_ويدجيتس_تشات_ثينكينج_ينديكاتور_ثينكينج_ينديكاتور_عند_ونماونت` | `codexy.tui.widgets.chat.thinking_indicator.ThinkingIndicator.on_unmount` | دالة |
| `كوديكسي_توي_ويدجيتس_تشات_ثينكينج_ينديكاتور_ثينكينج_ينديكاتور_واتش_ثينكينج_ثوانٍ` | `codexy.tui.widgets.chat.thinking_indicator.ThinkingIndicator.watch_thinking_seconds` | دالة |
| `كوديكسي_توي_ويدجيتس_تشات_كوماند_ريفيو_كوماند_ريفيو_نتيجة` | `codexy.tui.widgets.chat.command_review.CommandReviewResult` | دالة |
| `كوديكسي_توي_ويدجيتس_تشات_كوماند_ريفيو_كوماند_ريفيو_ويدجيت` | `codexy.tui.widgets.chat.command_review.CommandReviewWidget` | دالة |
| `كوديكسي_توي_ويدجيتس_تشات_كوماند_ريفيو_كوماند_ريفيو_ويدجيت_بويلد_راديو_خيارات` | `codexy.tui.widgets.chat.command_review.CommandReviewWidget.build_radio_options` | دالة |
| `كوديكسي_توي_ويدجيتس_تشات_كوماند_ريفيو_كوماند_ريفيو_ويدجيت_حدّث_كوماند_ديسبلي` | `codexy.tui.widgets.chat.command_review.CommandReviewWidget.update_command_display` | دالة |
| `كوديكسي_توي_ويدجيتس_تشات_كوماند_ريفيو_كوماند_ريفيو_ويدجيت_حدّث_يكسبلاناتيون_ديسبلي` | `codexy.tui.widgets.chat.command_review.CommandReviewWidget.update_explanation_display` | دالة |
| `كوديكسي_توي_ويدجيتس_تشات_كوماند_ريفيو_كوماند_ريفيو_ويدجيت_ضبط_تول_معلومات` | `codexy.tui.widgets.chat.command_review.CommandReviewWidget.set_tool_info` | دالة |
| `كوديكسي_توي_ويدجيتس_تشات_كوماند_ريفيو_كوماند_ريفيو_ويدجيت_ضبط_نمط` | `codexy.tui.widgets.chat.command_review.CommandReviewWidget.set_mode` | دالة |
| `كوديكسي_توي_ويدجيتس_تشات_كوماند_ريفيو_كوماند_ريفيو_ويدجيت_ضبط_يكسبلاناتيون` | `codexy.tui.widgets.chat.command_review.CommandReviewWidget.set_explanation` | دالة |
| `كوديكسي_توي_ويدجيتس_تشات_كوماند_ريفيو_كوماند_ريفيو_ويدجيت_عند_بوتون_بريسيد` | `codexy.tui.widgets.chat.command_review.CommandReviewWidget.on_button_pressed` | دالة |
| `كوديكسي_توي_ويدجيتس_تشات_كوماند_ريفيو_كوماند_ريفيو_ويدجيت_عند_راديو_ضبط_تشانجيد` | `codexy.tui.widgets.chat.command_review.CommandReviewWidget.on_radio_set_changed` | دالة |
| `كوديكسي_توي_ويدجيتس_تشات_كوماند_ريفيو_كوماند_ريفيو_ويدجيت_عند_مفتاح` | `codexy.tui.widgets.chat.command_review.CommandReviewWidget.on_key` | دالة |
| `كوديكسي_توي_ويدجيتس_تشات_كوماند_ريفيو_كوماند_ريفيو_ويدجيت_عند_ينبوت_سوبميتيد` | `codexy.tui.widgets.chat.command_review.CommandReviewWidget.on_input_submitted` | دالة |
| `كوديكسي_توي_ويدجيتس_تشات_كوماند_ريفيو_كوماند_ريفيو_ويدجيت_كومبوس` | `codexy.tui.widgets.chat.command_review.CommandReviewWidget.compose` | دالة |
| `كوديكسي_توي_ويدجيتس_تشات_كوماند_ريفيو_كوماند_ريفيو_ويدجيت_هاندل_ديسيسيون` | `codexy.tui.widgets.chat.command_review.CommandReviewWidget.handle_decision` | دالة |
| `كوديكسي_توي_ويدجيتس_تشات_ميساج_ديسبلي_أساس_ميساج_ديسبلي` | `codexy.tui.widgets.chat.message_display.BaseMessageDisplay` | دالة |
| `كوديكسي_توي_ويدجيتس_تشات_ميساج_ديسبلي_اسيستانت_ميساج_ديسبلي` | `codexy.tui.widgets.chat.message_display.AssistantMessageDisplay` | دالة |
| `كوديكسي_توي_ويدجيتس_تشات_ميساج_ديسبلي_اسيستانت_ميساج_ديسبلي_ألحق_نص` | `codexy.tui.widgets.chat.message_display.AssistantMessageDisplay.append_text` | دالة |
| `كوديكسي_توي_ويدجيتس_تشات_ميساج_ديسبلي_اسيستانت_ميساج_ديسبلي_حدّث_نص` | `codexy.tui.widgets.chat.message_display.AssistantMessageDisplay.update_text` | دالة |
| `كوديكسي_توي_ويدجيتس_تشات_ميساج_ديسبلي_اسيستانت_ميساج_ديسبلي_عند_بوتون_بريسيد` | `codexy.tui.widgets.chat.message_display.AssistantMessageDisplay.on_button_pressed` | دالة |
| `كوديكسي_توي_ويدجيتس_تشات_ميساج_ديسبلي_اسيستانت_ميساج_ديسبلي_فيناليز_نص` | `codexy.tui.widgets.chat.message_display.AssistantMessageDisplay.finalize_text` | دالة |
| `كوديكسي_توي_ويدجيتس_تشات_ميساج_ديسبلي_اسيستانت_ميساج_ديسبلي_كومبوس` | `codexy.tui.widgets.chat.message_display.AssistantMessageDisplay.compose` | دالة |
| `كوديكسي_توي_ويدجيتس_تشات_ميساج_ديسبلي_تول_استدعاء_ديسبلي` | `codexy.tui.widgets.chat.message_display.ToolCallDisplay` | دالة |
| `كوديكسي_توي_ويدجيتس_تشات_ميساج_ديسبلي_تول_استدعاء_ديسبلي_ألحق_ارجومينتس` | `codexy.tui.widgets.chat.message_display.ToolCallDisplay.append_arguments` | دالة |
| `كوديكسي_توي_ويدجيتس_تشات_ميساج_ديسبلي_تول_استدعاء_ديسبلي_عند_ماونت` | `codexy.tui.widgets.chat.message_display.ToolCallDisplay.on_mount` | دالة |
| `كوديكسي_توي_ويدجيتس_تشات_ميساج_ديسبلي_تول_استدعاء_ديسبلي_فيناليز_ارجومينتس` | `codexy.tui.widgets.chat.message_display.ToolCallDisplay.finalize_arguments` | دالة |
| `كوديكسي_توي_ويدجيتس_تشات_ميساج_ديسبلي_تول_استدعاء_ديسبلي_كومبوس` | `codexy.tui.widgets.chat.message_display.ToolCallDisplay.compose` | دالة |
| `كوديكسي_توي_ويدجيتس_تشات_ميساج_ديسبلي_تول_اوتبوت_ديسبلي` | `codexy.tui.widgets.chat.message_display.ToolOutputDisplay` | دالة |
| `كوديكسي_توي_ويدجيتس_تشات_ميساج_ديسبلي_تول_اوتبوت_ديسبلي_كومبوس` | `codexy.tui.widgets.chat.message_display.ToolOutputDisplay.compose` | دالة |
| `كوديكسي_توي_ويدجيتس_تشات_ميساج_ديسبلي_سيستيم_ميساج_ديسبلي` | `codexy.tui.widgets.chat.message_display.SystemMessageDisplay` | دالة |
| `كوديكسي_توي_ويدجيتس_تشات_ميساج_ديسبلي_وسير_ميساج_ديسبلي` | `codexy.tui.widgets.chat.message_display.UserMessageDisplay` | دالة |
| `كوديكسي_توي_ويدجيتس_تشات_ميساج_ديسبلي_وسير_ميساج_ديسبلي_حدّث_نص` | `codexy.tui.widgets.chat.message_display.UserMessageDisplay.update_text` | دالة |
| `كوديكسي_توي_ويدجيتس_تشات_ميساج_ديسبلي_وسير_ميساج_ديسبلي_كومبوس` | `codexy.tui.widgets.chat.message_display.UserMessageDisplay.compose` | دالة |
| `كوديكسي_توي_ويدجيتس_تشات_هيدير_تشات_هيدير` | `codexy.tui.widgets.chat.header.ChatHeader` | دالة |
| `كوديكسي_توي_ويدجيتس_تشات_هيدير_تشات_هيدير_حدّث_معلومات` | `codexy.tui.widgets.chat.header.ChatHeader.update_info` | دالة |
| `كوديكسي_توي_ويدجيتس_تشات_هيدير_تشات_هيدير_كومبوس` | `codexy.tui.widgets.chat.header.ChatHeader.compose` | دالة |
| `كوديكسي_توي_ويدجيتس_تشات_هيدير_تشات_هيدير_واتش_ابروفال_نمط` | `codexy.tui.widgets.chat.header.ChatHeader.watch_approval_mode` | دالة |
| `كوديكسي_توي_ويدجيتس_تشات_هيدير_تشات_هيدير_واتش_سيسيون_يد` | `codexy.tui.widgets.chat.header.ChatHeader.watch_session_id` | دالة |
| `كوديكسي_توي_ويدجيتس_تشات_هيدير_تشات_هيدير_واتش_كود` | `codexy.tui.widgets.chat.header.ChatHeader.watch_cwd` | دالة |
| `كوديكسي_توي_ويدجيتس_تشات_هيدير_تشات_هيدير_واتش_موديل` | `codexy.tui.widgets.chat.header.ChatHeader.watch_model` | دالة |
| `كوديكسي_توي_ويدجيتس_تشات_هيستوري_عرض_تشات_هيستوري_عرض` | `codexy.tui.widgets.chat.history_view.ChatHistoryView` | دالة |
| `كوديكسي_توي_ويدجيتس_تشات_هيستوري_عرض_تشات_هيستوري_عرض_أضف_ميساج` | `codexy.tui.widgets.chat.history_view.ChatHistoryView.add_message` | دالة |
| `كوديكسي_توي_ويدجيتس_تشات_هيستوري_عرض_تشات_هيستوري_عرض_امسح` | `codexy.tui.widgets.chat.history_view.ChatHistoryView.clear` | دالة |
| `كوديكسي_توي_ويدجيتس_تشات_ينبوت_اري_تشات_ينبوت_اري` | `codexy.tui.widgets.chat.input_area.ChatInputArea` | دالة |
| `كوديكسي_توي_ويدجيتس_تشات_ينبوت_اري_تشات_ينبوت_اري_اكتيون_سوبميت` | `codexy.tui.widgets.chat.input_area.ChatInputArea.action_submit` | دالة |
| `كوديكسي_توي_ويدجيتس_تشات_ينبوت_اري_تشات_ينبوت_اري_اكتيون_هيستوري_التالي` | `codexy.tui.widgets.chat.input_area.ChatInputArea.action_history_next` | دالة |
| `كوديكسي_توي_ويدجيتس_تشات_ينبوت_اري_تشات_ينبوت_اري_اكتيون_هيستوري_بريف` | `codexy.tui.widgets.chat.input_area.ChatInputArea.action_history_prev` | دالة |
| `كوديكسي_توي_ويدجيتس_تشات_ينبوت_اري_تشات_ينبوت_اري_امسح_ينبوت` | `codexy.tui.widgets.chat.input_area.ChatInputArea.clear_input` | دالة |
| `كوديكسي_توي_ويدجيتس_تشات_ينبوت_اري_تشات_ينبوت_اري_جلب_ينبوت_قيمة` | `codexy.tui.widgets.chat.input_area.ChatInputArea.get_input_value` | دالة |
| `كوديكسي_توي_ويدجيتس_تشات_ينبوت_اري_تشات_ينبوت_اري_ضبط_لودينج` | `codexy.tui.widgets.chat.input_area.ChatInputArea.set_loading` | دالة |
| `كوديكسي_توي_ويدجيتس_تشات_ينبوت_اري_تشات_ينبوت_اري_ضبط_هيستوري` | `codexy.tui.widgets.chat.input_area.ChatInputArea.set_history` | دالة |
| `كوديكسي_توي_ويدجيتس_تشات_ينبوت_اري_تشات_ينبوت_اري_ضبط_ينبوت_قيمة` | `codexy.tui.widgets.chat.input_area.ChatInputArea.set_input_value` | دالة |
| `كوديكسي_توي_ويدجيتس_تشات_ينبوت_اري_تشات_ينبوت_اري_عند_ماونت` | `codexy.tui.widgets.chat.input_area.ChatInputArea.on_mount` | دالة |
| `كوديكسي_توي_ويدجيتس_تشات_ينبوت_اري_تشات_ينبوت_اري_عند_مفتاح` | `codexy.tui.widgets.chat.input_area.ChatInputArea.on_key` | دالة |
| `كوديكسي_توي_ويدجيتس_تشات_ينبوت_اري_تشات_ينبوت_اري_عند_ونماونت` | `codexy.tui.widgets.chat.input_area.ChatInputArea.on_unmount` | دالة |
| `كوديكسي_توي_ويدجيتس_تشات_ينبوت_اري_تشات_ينبوت_اري_فوكوس_ينبوت` | `codexy.tui.widgets.chat.input_area.ChatInputArea.focus_input` | دالة |
| `كوديكسي_توي_ويدجيتس_تشات_ينبوت_اري_تشات_ينبوت_اري_كومبوس` | `codexy.tui.widgets.chat.input_area.ChatInputArea.compose` | دالة |
| `كوديكسي_توي_ويدجيتس_تشات_ينبوت_اري_تشات_ينبوت_اري_واتش_توكين_وساج_بيرسينت` | `codexy.tui.widgets.chat.input_area.ChatInputArea.watch_token_usage_percent` | دالة |
| `كوديكسي_توي_ويدجيتس_تشات_ينبوت_اري_تشات_ينبوت_اري_واتش_هل_لودينج` | `codexy.tui.widgets.chat.input_area.ChatInputArea.watch_is_loading` | دالة |
| `كوديكسي_توي_ويدجيتس_وفيرليس_ابروفال_وفيرلي_ابروفال_نمط_وفيرلي` | `codexy.tui.widgets.overlays.approval_overlay.ApprovalModeOverlay` | دالة |
| `كوديكسي_توي_ويدجيتس_وفيرليس_ابروفال_وفيرلي_ابروفال_نمط_وفيرلي_عند_خيار_قائمة_خيار_سيليكتيد` | `codexy.tui.widgets.overlays.approval_overlay.ApprovalModeOverlay.on_option_list_option_selected` | دالة |
| `كوديكسي_توي_ويدجيتس_وفيرليس_ابروفال_وفيرلي_ابروفال_نمط_وفيرلي_عند_ماونت` | `codexy.tui.widgets.overlays.approval_overlay.ApprovalModeOverlay.on_mount` | دالة |
| `كوديكسي_توي_ويدجيتس_وفيرليس_ابروفال_وفيرلي_ابروفال_نمط_وفيرلي_عند_مفتاح` | `codexy.tui.widgets.overlays.approval_overlay.ApprovalModeOverlay.on_key` | دالة |
| `كوديكسي_توي_ويدجيتس_وفيرليس_ابروفال_وفيرلي_ابروفال_نمط_وفيرلي_فوكوس_قائمة` | `codexy.tui.widgets.overlays.approval_overlay.ApprovalModeOverlay.focus_list` | دالة |
| `كوديكسي_توي_ويدجيتس_وفيرليس_ابروفال_وفيرلي_ابروفال_نمط_وفيرلي_كومبوس` | `codexy.tui.widgets.overlays.approval_overlay.ApprovalModeOverlay.compose` | دالة |
| `كوديكسي_توي_ويدجيتس_وفيرليس_ابروفال_وفيرلي_ابروفال_نمط_وفيرلي_واتش_كورينت_نمط` | `codexy.tui.widgets.overlays.approval_overlay.ApprovalModeOverlay.watch_current_mode` | دالة |
| `كوديكسي_توي_ويدجيتس_وفيرليس_موديل_وفيرلي_موديل_عنصر` | `codexy.tui.widgets.overlays.model_overlay.ModelItem` | دالة |
| `كوديكسي_توي_ويدجيتس_وفيرليس_موديل_وفيرلي_موديل_وفيرلي` | `codexy.tui.widgets.overlays.model_overlay.ModelOverlay` | دالة |
| `كوديكسي_توي_ويدجيتس_وفيرليس_موديل_وفيرلي_موديل_وفيرلي_عند_قائمة_عرض_سيليكتيد` | `codexy.tui.widgets.overlays.model_overlay.ModelOverlay.on_list_view_selected` | دالة |
| `كوديكسي_توي_ويدجيتس_وفيرليس_موديل_وفيرلي_موديل_وفيرلي_عند_ماونت` | `codexy.tui.widgets.overlays.model_overlay.ModelOverlay.on_mount` | دالة |
| `كوديكسي_توي_ويدجيتس_وفيرليس_موديل_وفيرلي_موديل_وفيرلي_عند_مفتاح` | `codexy.tui.widgets.overlays.model_overlay.ModelOverlay.on_key` | دالة |
| `كوديكسي_توي_ويدجيتس_وفيرليس_موديل_وفيرلي_موديل_وفيرلي_فوكوس_قائمة` | `codexy.tui.widgets.overlays.model_overlay.ModelOverlay.focus_list` | دالة |
| `كوديكسي_توي_ويدجيتس_وفيرليس_موديل_وفيرلي_موديل_وفيرلي_كومبوس` | `codexy.tui.widgets.overlays.model_overlay.ModelOverlay.compose` | دالة |
| `كوديكسي_توي_ويدجيتس_وفيرليس_موديل_وفيرلي_موديل_وفيرلي_واتش_افيلابل_موديلس` | `codexy.tui.widgets.overlays.model_overlay.ModelOverlay.watch_available_models` | دالة |
| `كوديكسي_توي_ويدجيتس_وفيرليس_موديل_وفيرلي_موديل_وفيرلي_واتش_كان_سويتش` | `codexy.tui.widgets.overlays.model_overlay.ModelOverlay.watch_can_switch` | دالة |
| `كوديكسي_توي_ويدجيتس_وفيرليس_موديل_وفيرلي_موديل_وفيرلي_واتش_كورينت_موديل` | `codexy.tui.widgets.overlays.model_overlay.ModelOverlay.watch_current_model` | دالة |
| `كوديكسي_توي_ويدجيتس_وفيرليس_هيستوري_وفيرلي_هيستوري_وفيرلي` | `codexy.tui.widgets.overlays.history_overlay.HistoryOverlay` | دالة |
| `كوديكسي_توي_ويدجيتس_وفيرليس_هيستوري_وفيرلي_هيستوري_وفيرلي_ضبط_هيستوري` | `codexy.tui.widgets.overlays.history_overlay.HistoryOverlay.set_history` | دالة |
| `كوديكسي_توي_ويدجيتس_وفيرليس_هيستوري_وفيرلي_هيستوري_وفيرلي_عند_قائمة_عرض_سيليكتيد` | `codexy.tui.widgets.overlays.history_overlay.HistoryOverlay.on_list_view_selected` | دالة |
| `كوديكسي_توي_ويدجيتس_وفيرليس_هيستوري_وفيرلي_هيستوري_وفيرلي_عند_مفتاح` | `codexy.tui.widgets.overlays.history_overlay.HistoryOverlay.on_key` | دالة |
| `كوديكسي_توي_ويدجيتس_وفيرليس_هيستوري_وفيرلي_هيستوري_وفيرلي_كومبوس` | `codexy.tui.widgets.overlays.history_overlay.HistoryOverlay.compose` | دالة |
| `كوديكسي_توي_ويدجيتس_وفيرليس_هيلب_وفيرلي_هيلب_وفيرلي` | `codexy.tui.widgets.overlays.help_overlay.HelpOverlay` | دالة |
| `كوديكسي_توي_ويدجيتس_وفيرليس_هيلب_وفيرلي_هيلب_وفيرلي_عند_مفتاح` | `codexy.tui.widgets.overlays.help_overlay.HelpOverlay.on_key` | دالة |
| `كوديكسي_توي_ويدجيتس_وفيرليس_هيلب_وفيرلي_هيلب_وفيرلي_كومبوس` | `codexy.tui.widgets.overlays.help_overlay.HelpOverlay.compose` | دالة |
| `كوديكسي_وتيلس_توكين_وتيلس_ابروكسيمات_توكينس_وسيد` | `codexy.utils.token_utils.approximate_tokens_used` | دالة |
| `كوديكسي_وتيلس_حدّث_تشيكير_تشيك_فور_وبداتيس` | `codexy.utils.update_checker.check_for_updates` | دالة |
| `كوديكسي_وتيلس_حدّث_تشيكير_حدّث_تشيك_حالة` | `codexy.utils.update_checker.UpdateCheckState` | دالة |
| `كوديكسي_وتيلس_حدّث_تشيكير_حدّث_معلومات` | `codexy.utils.update_checker.UpdateInfo` | دالة |
| `كوديكسي_وتيلس_ستوراج_أضف_إلى_هيستوري` | `codexy.utils.storage.add_to_history` | دالة |
| `كوديكسي_وتيلس_ستوراج_امسح_كوماند_هيستوري` | `codexy.utils.storage.clear_command_history` | دالة |
| `كوديكسي_وتيلس_ستوراج_حمّل_كوماند_هيستوري` | `codexy.utils.storage.load_command_history` | دالة |
| `كوديكسي_وتيلس_ستوراج_ساف_كوماند_هيستوري` | `codexy.utils.storage.save_command_history` | دالة |
| `كوديكسي_وتيلس_ستوراج_هل_سينسيتيف_كوماند` | `codexy.utils.storage.is_sensitive_command` | دالة |
| `كوديكسي_وتيلس_ستوراج_هيستوري_إعداد` | `codexy.utils.storage.HistoryConfig` | دالة |
| `كوديكسي_وتيلس_ستوراج_هيستوري_ينتري` | `codexy.utils.storage.HistoryEntry` | دالة |
| `كوديكسي_وتيلس_سيكوريتي_تشيك_تشيك_فيليس` | `codexy.utils.security_check.check_files` | دالة |
| `كوديكسي_وتيلس_سيكوريتي_تشيك_سوسبيسياوس_ملف_نتيجة` | `codexy.utils.security_check.SuspiciousFileResult` | دالة |
| `كوديكسي_وتيلس_سيكوريتي_تشيك_سيكوريتي_تشيكير` | `codexy.utils.security_check.SecurityChecker` | دالة |
| `كوديكسي_وتيلس_سيكوريتي_تشيك_سيكوريتي_تشيكير_تشيك_سطر` | `codexy.utils.security_check.SecurityChecker.check_line` | دالة |
| `كوديكسي_وتيلس_سيكوريتي_تشيك_سيكوريتي_تشيكير_تشيك_فيليس_ويث_سيكريتلينت` | `codexy.utils.security_check.SecurityChecker.check_files_with_secretlint` | دالة |
| `كوديكسي_وتيلس_سيكوريتي_تشيك_سيكوريتي_تشيكير_تشيك_ملف` | `codexy.utils.security_check.SecurityChecker.check_file` | دالة |
| `كوديكسي_وتيلس_سيكوريتي_تشيك_سيكوريتي_تشيكير_تشيك_ملف_حجم` | `codexy.utils.security_check.SecurityChecker.check_file_size` | دالة |
| `كوديكسي_وتيلس_فيليسيستيم_تشيك_ين_جيت` | `codexy.utils.filesystem.check_in_git` | دالة |
| `كوديكسي_وتيلس_فيليسيستيم_شورت_كود` | `codexy.utils.filesystem.short_cwd` | دالة |
| `كوديكسي_وتيلس_فيليسيستيم_شورتين_مسار` | `codexy.utils.filesystem.shorten_path` | دالة |
| `كوديكسي_وتيلس_موديل_معلومات_جلب_أقصى_توكينس_فور_موديل` | `codexy.utils.model_info.get_max_tokens_for_model` | دالة |
| `كوديكسي_وتيلس_موديل_معلومات_جلب_موديل_أقصى_توكينس` | `codexy.utils.model_info.get_model_max_tokens` | دالة |
| `كوديكسي_وتيلس_موديل_معلومات_موديل_معلومات` | `codexy.utils.model_info.ModelInfo` | دالة |
| `كوديكسي_وتيلس_موديل_وتيلس_بريلود_موديلس` | `codexy.utils.model_utils.preload_models` | دالة |
| `كوديكسي_وتيلس_موديل_وتيلس_جلب_افيلابل_موديلس` | `codexy.utils.model_utils.get_available_models` | دالة |
| `كوديكسي_وتيلس_موديل_وتيلس_رتّب_موديلس_فور_ديسبلي` | `codexy.utils.model_utils.sort_models_for_display` | دالة |
| `كوديكسي_وتيلس_موديل_وتيلس_فورمات_موديل_فور_ديسبلي` | `codexy.utils.model_utils.format_model_for_display` | دالة |
| `كوديكسي_وتيلس_موديل_وتيلس_هل_موديل_سوبورتيد` | `codexy.utils.model_utils.is_model_supported` | دالة |
| `كوديكسي_يكسيبتيونس_إعداد_خطأ` | `codexy.exceptions.ConfigError` | دالة |
| `كوديكسي_يكسيبتيونس_تول_خطأ` | `codexy.exceptions.ToolError` | دالة |
| `كوديكسي_يكسيبتيونس_كوديكسي_خطأ` | `codexy.exceptions.codexyError` | دالة |
| `كوديكسي_إعداد_افتراضي_FULL_AUTO_ERROR_MODE` | `codexy.config.DEFAULT_FULL_AUTO_ERROR_MODE` | ثابت |
| `كوديكسي_إعداد_افتراضي_FULL_ستداوت` | `codexy.config.DEFAULT_FULL_STDOUT` | ثابت |
| `كوديكسي_إعداد_افتراضي_FULL_كونتيكست_MODEL` | `codexy.config.DEFAULT_FULL_CONTEXT_MODEL` | ثابت |
| `كوديكسي_إعداد_افتراضي_ابروفال_MODE` | `codexy.config.DEFAULT_APPROVAL_MODE` | ثابت |
| `كوديكسي_إعداد_افتراضي_اجينتيك_MODEL` | `codexy.config.DEFAULT_AGENTIC_MODEL` | ثابت |
| `كوديكسي_إعداد_افتراضي_ميموري_KEEP_ريسينت_ميساجيس` | `codexy.config.DEFAULT_MEMORY_KEEP_RECENT_MESSAGES` | ثابت |
| `كوديكسي_إعداد_افتراضي_ميموري_كومبريسيون_ثريشولد_عامل` | `codexy.config.DEFAULT_MEMORY_COMPRESSION_THRESHOLD_FACTOR` | ثابت |
| `كوديكسي_إعداد_افتراضي_ميموري_ينابل_كومبريسيون` | `codexy.config.DEFAULT_MEMORY_ENABLE_COMPRESSION` | ثابت |
| `كوديكسي_إعداد_افتراضي_ميموري_ينابليد` | `codexy.config.DEFAULT_MEMORY_ENABLED` | ثابت |
| `كوديكسي_إعداد_افتراضي_نوتيفي` | `codexy.config.DEFAULT_NOTIFY` | ثابت |
| `كوديكسي_إعداد_افتراضي_هيستوري_MAX_SIZE` | `codexy.config.DEFAULT_HISTORY_MAX_SIZE` | ثابت |
| `كوديكسي_إعداد_افتراضي_هيستوري_SAVE` | `codexy.config.DEFAULT_HISTORY_SAVE` | ثابت |
| `كوديكسي_إعداد_افتراضي_ينستروكتيونس` | `codexy.config.DEFAULT_INSTRUCTIONS` | ثابت |
| `كوديكسي_إعداد_بروجيكت_DOC_MAX_BYTES` | `codexy.config.PROJECT_DOC_MAX_BYTES` | ثابت |
| `كوديكسي_إعداد_وبيني_API_KEY` | `codexy.config.OPENAI_API_KEY` | ثابت |
| `كوديكسي_إعداد_وبيني_BASE_URL` | `codexy.config.OPENAI_BASE_URL` | ثابت |
| `كوديكسي_ابروفالس_TYPE_تشيكينج` | `codexy.approvals.TYPE_CHECKING` | ثابت |
| `كوديكسي_باكاج_NAME` | `codexy.PACKAGE_NAME` | ثابت |
| `كوديكسي_تولس_ابلي_باتش_تول_ADD_FILE_بريفيكس` | `codexy.tools.apply_patch_tool.ADD_FILE_PREFIX` | ثابت |
| `كوديكسي_تولس_ابلي_باتش_تول_END_OF_FILE_بريفيكس` | `codexy.tools.apply_patch_tool.END_OF_FILE_PREFIX` | ثابت |
| `كوديكسي_تولس_ابلي_باتش_تول_HUNK_ADD_LINE_بريفيكس` | `codexy.tools.apply_patch_tool.HUNK_ADD_LINE_PREFIX` | ثابت |
| `كوديكسي_تولس_ابلي_باتش_تول_HUNK_DEL_LINE_بريفيكس` | `codexy.tools.apply_patch_tool.HUNK_DEL_LINE_PREFIX` | ثابت |
| `كوديكسي_تولس_ابلي_باتش_تول_HUNK_كونتيكست_LINE_بريفيكس` | `codexy.tools.apply_patch_tool.HUNK_CONTEXT_LINE_PREFIX` | ثابت |
| `كوديكسي_تولس_ابلي_باتش_تول_HUNK_هيدير_بريفيكس` | `codexy.tools.apply_patch_tool.HUNK_HEADER_PREFIX` | ثابت |
| `كوديكسي_تولس_ابلي_باتش_تول_MOVE_FILE_TO_بريفيكس` | `codexy.tools.apply_patch_tool.MOVE_FILE_TO_PREFIX` | ثابت |
| `كوديكسي_تولس_ابلي_باتش_تول_PATCH_بريفيكس` | `codexy.tools.apply_patch_tool.PATCH_PREFIX` | ثابت |
| `كوديكسي_تولس_ابلي_باتش_تول_PATCH_سوفيكس` | `codexy.tools.apply_patch_tool.PATCH_SUFFIX` | ثابت |
| `كوديكسي_تولس_ابلي_باتش_تول_احذف_FILE_بريفيكس` | `codexy.tools.apply_patch_tool.DELETE_FILE_PREFIX` | ثابت |
| `كوديكسي_تولس_ابلي_باتش_تول_حدّث_FILE_بريفيكس` | `codexy.tools.apply_patch_tool.UPDATE_FILE_PREFIX` | ثابت |
| `كوديكسي_توي_اب_باكاج_NAME` | `codexy.tui.app.PACKAGE_NAME` | ثابت |
| `كوديكسي_توي_اب_كوديكس_توي_اب_افتراضي_CSS` | `codexy.tui.app.CodexTuiApp.DEFAULT_CSS` | ثابت |
| `كوديكسي_توي_ويدجيتس_تشات_ثينكينج_ينديكاتور_ثينكينج_ينديكاتور_افتراضي_CSS` | `codexy.tui.widgets.chat.thinking_indicator.ThinkingIndicator.DEFAULT_CSS` | ثابت |
| `كوديكسي_توي_ويدجيتس_تشات_كوماند_ريفيو_كوماند_ريفيو_ويدجيت_افتراضي_CSS` | `codexy.tui.widgets.chat.command_review.CommandReviewWidget.DEFAULT_CSS` | ثابت |
| `كوديكسي_توي_ويدجيتس_تشات_ميساج_ديسبلي_أساس_ميساج_ديسبلي_افتراضي_CSS` | `codexy.tui.widgets.chat.message_display.BaseMessageDisplay.DEFAULT_CSS` | ثابت |
| `كوديكسي_توي_ويدجيتس_تشات_ميساج_ديسبلي_اسيستانت_ميساج_ديسبلي_افتراضي_CSS` | `codexy.tui.widgets.chat.message_display.AssistantMessageDisplay.DEFAULT_CSS` | ثابت |
| `كوديكسي_توي_ويدجيتس_تشات_ميساج_ديسبلي_اسيستانت_ميساج_ديسبلي_ثروتل_ينتيرفال` | `codexy.tui.widgets.chat.message_display.AssistantMessageDisplay.THROTTLE_INTERVAL` | ثابت |
| `كوديكسي_توي_ويدجيتس_تشات_ميساج_ديسبلي_تول_استدعاء_ديسبلي_افتراضي_CSS` | `codexy.tui.widgets.chat.message_display.ToolCallDisplay.DEFAULT_CSS` | ثابت |
| `كوديكسي_توي_ويدجيتس_تشات_ميساج_ديسبلي_تول_اوتبوت_ديسبلي_افتراضي_CSS` | `codexy.tui.widgets.chat.message_display.ToolOutputDisplay.DEFAULT_CSS` | ثابت |
| `كوديكسي_توي_ويدجيتس_تشات_ميساج_ديسبلي_سيستيم_ميساج_ديسبلي_افتراضي_CSS` | `codexy.tui.widgets.chat.message_display.SystemMessageDisplay.DEFAULT_CSS` | ثابت |
| `كوديكسي_توي_ويدجيتس_تشات_ميساج_ديسبلي_وسير_ميساج_ديسبلي_افتراضي_CSS` | `codexy.tui.widgets.chat.message_display.UserMessageDisplay.DEFAULT_CSS` | ثابت |
| `كوديكسي_توي_ويدجيتس_تشات_هيدير_تشات_هيدير_افتراضي_CSS` | `codexy.tui.widgets.chat.header.ChatHeader.DEFAULT_CSS` | ثابت |
| `كوديكسي_توي_ويدجيتس_تشات_هيستوري_عرض_تشات_هيستوري_عرض_افتراضي_CSS` | `codexy.tui.widgets.chat.history_view.ChatHistoryView.DEFAULT_CSS` | ثابت |
| `كوديكسي_توي_ويدجيتس_تشات_ينبوت_اري_تشات_ينبوت_اري_افتراضي_CSS` | `codexy.tui.widgets.chat.input_area.ChatInputArea.DEFAULT_CSS` | ثابت |
| `كوديكسي_توي_ويدجيتس_وفيرليس_ابروفال_وفيرلي_ابروفال_نمط_وفيرلي_افتراضي_CSS` | `codexy.tui.widgets.overlays.approval_overlay.ApprovalModeOverlay.DEFAULT_CSS` | ثابت |
| `كوديكسي_توي_ويدجيتس_وفيرليس_موديل_وفيرلي_موديل_وفيرلي_افتراضي_CSS` | `codexy.tui.widgets.overlays.model_overlay.ModelOverlay.DEFAULT_CSS` | ثابت |
| `كوديكسي_توي_ويدجيتس_وفيرليس_هيستوري_وفيرلي_هيستوري_وفيرلي_افتراضي_CSS` | `codexy.tui.widgets.overlays.history_overlay.HistoryOverlay.DEFAULT_CSS` | ثابت |
| `كوديكسي_توي_ويدجيتس_وفيرليس_هيلب_وفيرلي_هيلب_وفيرلي_افتراضي_CSS` | `codexy.tui.widgets.overlays.help_overlay.HelpOverlay.DEFAULT_CSS` | ثابت |
| `كوديكسي_وتيلس_توكين_وتيلس_CHARS_PER_TOKEN_يستيمات` | `codexy.utils.token_utils.CHARS_PER_TOKEN_ESTIMATE` | ثابت |
| `كوديكسي_وتيلس_حدّث_تشيكير_PYPI_URL_تيمبلات` | `codexy.utils.update_checker.PYPI_URL_TEMPLATE` | ثابت |
| `كوديكسي_وتيلس_حدّث_تشيكير_باكاج_NAME` | `codexy.utils.update_checker.PACKAGE_NAME` | ثابت |
| `كوديكسي_وتيلس_حدّث_تشيكير_حدّث_CHECK_فريكوينسي_ثوانٍ` | `codexy.utils.update_checker.UPDATE_CHECK_FREQUENCY_SECONDS` | ثابت |
| `كوديكسي_وتيلس_موديل_معلومات_افتراضي_MAX_توكينس` | `codexy.utils.model_info.DEFAULT_MAX_TOKENS` | ثابت |
| `كوديكسي_وتيلس_موديل_وتيلس_MODEL_LIST_مهلة_ثوانٍ` | `codexy.utils.model_utils.MODEL_LIST_TIMEOUT_SECONDS` | ثابت |
