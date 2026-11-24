# principle-boundary-discipline

**المبدأ:** الـ validation والـ type narrowing ومعالجة الأخطاء مكانهم عند حدود النظام: CLI، config، APIs خارجية، الشبكة. جوّا النظام ثق بالـ types: لا validation مكرر، ولا null checks زيادة.

**الطريقة:**
- حوّل البيانات الخام لـ domain types عند الحد، وخلّي types الـ framework والـ transport برّا الواجهة العامة.
- الـ business logic بتكون pure functions ما بتعتمد على الـ framework، والطبقة اللي بتناديها بتكون رفيعة.

**فحصين:**
- هل البيانات عم تعبر حد هلأ؟ لو لا، الـ validation زيادة.
- هل هاد ممكن يكون pure function؟ لو آه، افصله.

**متى بتشتغل:** لما تربط validation أو error handling أو adapters.
