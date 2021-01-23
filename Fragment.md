## 1、静态加载
> 派生自Fragment类，重写onCreateView方法，在容器activity的布局中以< fragment />的标签指定fragment的全限类名。
``` kotlin
package com.abala.architect.up.fragment

import android.os.Bundle
import android.view.LayoutInflater
import android.view.View
import android.view.ViewGroup
import com.abala.architect.R

class StaticsFragment : BaseFragment() {
    override fun onCreateView(
        inflater: LayoutInflater,
        container: ViewGroup?,
        savedInstanceState: Bundle?
    ): View? {
        //设置静态Fragment的布局
        return inflater.inflate(R.layout.fragment_statics, container, false)
    }
}

<?xml version="1.0" encoding="utf-8"?>
<androidx.constraintlayout.widget.ConstraintLayout xmlns:android="http://schemas.android.com/apk/res/android"
    xmlns:app="http://schemas.android.com/apk/res-auto"
    xmlns:tools="http://schemas.android.com/tools"
    android:layout_width="match_parent"
    android:layout_height="match_parent"
    tools:context=".MainActivity">

    <fragment
        android:id="@+id/fragment_statics"
        android:name="com.abala.architect.up.fragment.StaticsFragment"
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        app:layout_constraintBottom_toBottomOf="parent"
        app:layout_constraintLeft_toLeftOf="parent"
        app:layout_constraintRight_toRightOf="parent"
        app:layout_constraintTop_toTopOf="parent" />

</androidx.constraintlayout.widget.ConstraintLayout>
```

> 动态fragment
``` koltin
package com.abala.architect.up.fragment

import android.os.Bundle
import android.view.LayoutInflater
import android.view.View
import android.view.ViewGroup
import androidx.fragment.app.Fragment
import com.abala.architect.R

class StaticsFragment : Fragment() {
    /**
    初次显示
    2021-01-19 20:53:06.205 26785-26785/com.abala.architect I/BaseFragment: onInflate
    2021-01-19 20:53:06.205 26785-26785/com.abala.architect I/BaseFragment: onAttach
    2021-01-19 20:53:06.205 26785-26785/com.abala.architect I/BaseFragment: onCreate
    2021-01-19 20:53:06.245 26785-26785/com.abala.architect I/BaseFragment: onViewCreated
    2021-01-19 20:53:06.278 26785-26785/com.abala.architect I/BaseFragment: onActivityCreated
    2021-01-19 20:53:06.278 26785-26785/com.abala.architect I/BaseFragment: onViewStateRestored
    2021-01-19 20:53:06.278 26785-26785/com.abala.architect I/BaseFragment: onStart
    2021-01-19 20:53:06.280 26785-26785/com.abala.architect I/BaseFragment: onResume
    HOME
    2021-01-19 20:55:15.285 26785-26785/com.abala.architect I/BaseFragment: onPause
    2021-01-19 20:55:16.139 26785-26785/com.abala.architect I/BaseFragment: onStop
    2021-01-19 20:55:16.141 26785-26785/com.abala.architect I/BaseFragment: onSaveInstanceState
    再次进入
    2021-01-19 20:55:33.674 26785-26785/com.abala.architect I/BaseFragment: onStart
    2021-01-19 20:55:33.675 26785-26785/com.abala.architect I/BaseFragment: onResume
    BACK
    2021-01-19 20:55:43.518 26785-26785/com.abala.architect I/BaseFragment: onPause
    2021-01-19 20:55:44.324 26785-26785/com.abala.architect I/BaseFragment: onStop
    2021-01-19 20:55:44.325 26785-26785/com.abala.architect I/BaseFragment: onDestroyView
    2021-01-19 20:55:44.325 26785-26785/com.abala.architect I/BaseFragment: onDestroy
    2021-01-19 20:55:44.325 26785-26785/com.abala.architect I/BaseFragment: onDetach
     */
    override fun onCreateView(
        inflater: LayoutInflater,
        container: ViewGroup?,
        savedInstanceState: Bundle?
    ): View? {
        //设置静态Fragment的布局
        return inflater.inflate(R.layout.fragment_statics, container, false)
    }
}
```
## 2、动态加载

> 通过supportFragmentManager添加，移除，替代，入栈，弹出等操作
``` koltin
package com.abala.architect

import androidx.appcompat.app.AppCompatActivity
import android.os.Bundle
import androidx.fragment.app.commit
import com.abala.architect.up.fragment.DynamicFragment

class MainActivity : AppCompatActivity() {

    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        setContentView(R.layout.activity_main)
        //判空防止activity重建重复添加fragment
        if (savedInstanceState == null) {
            val tag = "Dynamic"
            supportFragmentManager.commit {
                val fragment = DynamicFragment()

                //通过arguments传递数据
                val data = Bundle()
                data.putString("info", "From activity text.")
                fragment.arguments = data

                //隐藏前一个fragment
                //hide(fragment)

                //注意add与replace 有多个fragment时两种不要混合使用，replace会先移除容器中的所有fragment
                add(R.id.fragment_container, fragment, tag)
                //实现BACK键回退上一个Fragment,要添加到回退栈
                addToBackStack(tag)
                //对应addToBackStack的退出方法
                //supportFragmentManager.popBackStack()
                //supportFragmentManager.popBackStack(tag,1)

                //remove前要做判断空值与added
                //if ((fragment != null) && fragment.isAdded) {
                //    remove(fragment)
                //}
            }
            //查找fragment的两种方法
            //supportFragmentManager.findFragmentById(R.id.fragment_statics)
            //supportFragmentManager.findFragmentByTag("")
            //fragment 嵌套 回退问题 使用navigation 管理fragment
        }
    }
}

```
> 动态fragment
``` koltin
package com.abala.architect.up.fragment

import android.content.Intent
import android.os.Bundle
import android.view.LayoutInflater
import android.view.View
import android.view.ViewGroup
import com.abala.architect.R
import kotlinx.android.synthetic.main.fragment_dynamic.*

//不要写带参数的构造函数，Activity发生重建时恢复时只会调用无参构造函数
class DynamicFragment : BaseFragment() {
    /**
    首次进入
    2021-01-19 21:17:18.462 29816-29816/com.abala.architect I/BaseFragment: onAttach
    2021-01-19 21:17:18.462 29816-29816/com.abala.architect I/BaseFragment: onCreate
    2021-01-19 21:17:18.465 29985-29985/com.abala.architect I/BaseFragment: onCreateView
    2021-01-19 21:17:18.465 29816-29816/com.abala.architect I/BaseFragment: onViewCreated
    2021-01-19 21:17:18.465 29816-29816/com.abala.architect I/BaseFragment: onActivityCreated
    2021-01-19 21:17:18.465 29816-29816/com.abala.architect I/BaseFragment: onViewStateRestored
    2021-01-19 21:17:18.466 29816-29816/com.abala.architect I/BaseFragment: onStart
    2021-01-19 21:17:18.469 29816-29816/com.abala.architect I/BaseFragment: onResume
    HOME
    2021-01-19 21:17:26.494 29816-29816/com.abala.architect I/BaseFragment: onPause
    2021-01-19 21:17:27.260 29816-29816/com.abala.architect I/BaseFragment: onStop
    2021-01-19 21:17:27.263 29816-29816/com.abala.architect I/BaseFragment: onSaveInstanceState
    再次进入
    2021-01-19 21:17:31.916 29816-29816/com.abala.architect I/BaseFragment: onStart
    2021-01-19 21:17:31.921 29816-29816/com.abala.architect I/BaseFragment: onResume
    BACK
    2021-01-19 21:17:35.852 29816-29816/com.abala.architect I/BaseFragment: onPause
    2021-01-19 21:17:36.598 29816-29816/com.abala.architect I/BaseFragment: onStop
    2021-01-19 21:17:36.603 29816-29816/com.abala.architect I/BaseFragment: onDestroyView
    2021-01-19 21:17:36.603 29816-29816/com.abala.architect I/BaseFragment: onDestroy
    2021-01-19 21:17:36.603 29816-29816/com.abala.architect I/BaseFragment: onDetach
     *
     */
    override fun onCreateView(
        inflater: LayoutInflater,
        container: ViewGroup?,
        savedInstanceState: Bundle?
    ): View? {
        super.onCreateView(inflater, container, savedInstanceState)
        val v: View? = inflater.inflate(R.layout.fragment_dynamic, container, false)
        return v ?: super.onCreateView(inflater, container, savedInstanceState)
    }

    override fun onViewCreated(view: View, savedInstanceState: Bundle?) {
        super.onViewCreated(view, savedInstanceState)
        //arguments授受来自activity的数据
        info.text = arguments?.getString("info")
        info.setOnClickListener {
            startActivity(Intent(activity, ContainerActivity::class.java))
        }
    }
}
```
## 3、activity重建时用来缓存数据

> 设置retainInstance 为true,使fragment非中断保存，fragment会跳过onDestroy直接进行onDetach（界面消失、对象还在），而fragment重建时，也会跳过onCreate，而onAttach和onActivityCreated还是会被调用。需要注意的是，要使用这种操作的fragment不能加入backStack后退栈中。并且，被保存的fragment实例不会保持太久，若长时间没有容器承载它，也会被系统回收掉的。

``` koltin
package com.abala.architect.up.fragment

import android.graphics.Bitmap
import android.os.Bundle
//StoreFragment作为activity发生重建后保存数据
class StoreFragment : BaseFragment() {
    //需要保存的数据
    var cacheImage: Bitmap? = null
    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        //设置非中断保存
        retainInstance = true
    }
}
```

## 4、使用Fragment常见问题

> * 1、问题：getActivity()报空指针错误。
原因：如在执行异步任务通过handler发送消息回fragment时执行代码，已进入其它界面。
方案：在onAttach方法保存Activity，注意activity的释放，防止内存泄漏。

> * 2、问题：Can not perform this action after onSaveInstanceState错误。
原因：FragmentTransaction.commit()在onSaveInstanceState(outState: Bundle)后执行报错。
方案：避免在子线程执行commit操作，不要在onSaveInstanceState之后调用commit。

> * 3、问题：Fragment重叠。
原因：activity发生重建时，会重走onCreate方法。如果使用add方法，系统的恢复机制也会使用add方法，fragment会add两次。
方案：在add之前判断SaveInstanceState为空时add,或者使用replace代替add方法，开发者选项，不保留活动，可以模拟界面重建。

## 5、源码导读

> I、 getSupportFragmentManager()

1 FragmentActivity
AMS控制FragmentActivity的生命周期，
FragmentActivity通过FragmentController控制fragment的生命周期，
FragmentActivity 持有FragmentController。

2 FragmentController

FragmentController代理分发生命周期等，
FragmentController持有FragmentHostCallback。

3 FragmentHostCallback

FragmentHostCallback 抽象类实现与分发，
FragmentContainer View相关的容器抽象类，
FragmentHostCallback 实现FragmentContainer，
FragmentHostCallback 持有FragmentManagerImpl。

4 FragmentManager
FragmentManager 抽象出各种操作，
FragmentManagerImpl 具体实现管理。

> II、 beginTransaction()

FragmentTransaction 抽象对fragment的操作。

BackStackRecord 是FragmentTransaction的实现类

Op 每一次的操作封装

> III、 add()

添加一个操作对象Op到ArrayList

> IV、 commit()

``` java
    /**
     * Schedules a commit of this transaction.  The commit does
     * not happen immediately; it will be scheduled as work on the main thread
     * to be done the next time that thread is ready.
     *
     * <p class="note">A transaction can only be committed with this method
     * prior to its containing activity saving its state.  If the commit is
     * attempted after that point, an exception will be thrown.  This is
     * because the state after the commit can be lost if the activity needs to
     * be restored from its state.  See {@link #commitAllowingStateLoss()} for
     * situations where it may be okay to lose the commit.</p>
     *
     * @return Returns the identifier of this transaction's back stack entry,
     * if {@link #addToBackStack(String)} had been called.  Otherwise, returns
     * a negative number.
     */
    public abstract int commit();

    /**
     * Like {@link #commit} but allows the commit to be executed after an
     * activity's state is saved.  This is dangerous because the commit can
     * be lost if the activity needs to later be restored from its state, so
     * this should only be used for cases where it is okay for the UI state
     * to change unexpectedly on the user.
     */
    public abstract int commitAllowingStateLoss();

    /**
     * Commits this transaction synchronously. Any added fragments will be
     * initialized and brought completely to the lifecycle state of their host
     * and any removed fragments will be torn down accordingly before this
     * call returns. Committing a transaction in this way allows fragments
     * to be added as dedicated, encapsulated components that monitor the
     * lifecycle state of their host while providing firmer ordering guarantees
     * around when those fragments are fully initialized and ready. Fragments
     * that manage views will have those views created and attached.
     *
     * <p>Calling <code>commitNow</code> is preferable to calling
     * {@link #commit()} followed by {@link FragmentManager#executePendingTransactions()}
     * as the latter will have the side effect of attempting to commit <em>all</em>
     * currently pending transactions whether that is the desired behavior
     * or not.</p>
     *
     * <p>Transactions committed in this way may not be added to the
     * FragmentManager's back stack, as doing so would break other expected
     * ordering guarantees for other asynchronously committed transactions.
     * This method will throw {@link IllegalStateException} if the transaction
     * previously requested to be added to the back stack with
     * {@link #addToBackStack(String)}.</p>
     *
     * <p class="note">A transaction can only be committed with this method
     * prior to its containing activity saving its state.  If the commit is
     * attempted after that point, an exception will be thrown.  This is
     * because the state after the commit can be lost if the activity needs to
     * be restored from its state.  See {@link #commitAllowingStateLoss()} for
     * situations where it may be okay to lose the commit.</p>
     */
    public abstract void commitNow();

    /**
     * Like {@link #commitNow} but allows the commit to be executed after an
     * activity's state is saved.  This is dangerous because the commit can
     * be lost if the activity needs to later be restored from its state, so
     * this should only be used for cases where it is okay for the UI state
     * to change unexpectedly on the user.
     */
    public abstract void commitNowAllowingStateLoss();


    /**
     * Only call from main thread!
     */
    boolean execPendingActions(boolean allowStateLoss) {
        ensureExecReady(allowStateLoss);

        boolean didSomething = false;
        while (generateOpsForPendingActions(mTmpRecords, mTmpIsPop)) {
            mExecutingActions = true;
            try {
                removeRedundantOperationsAndExecute(mTmpRecords, mTmpIsPop);
            } finally {
                cleanupExec();
            }
            didSomething = true;
        }

        updateOnBackPressedCallbackEnabled();
        doPendingDeferredStart();
        mFragmentStore.burpActive();

        return didSomething;
    }
	

    /**
     * Executes a subset of a list of BackStackRecords, all of which either allow reordering or
     * do not allow ordering.
     * @param records A list of BackStackRecords that are to be executed
     * @param isRecordPop The direction that these records are being run.
     * @param startIndex The index of the first record in <code>records</code> to be executed
     * @param endIndex One more than the final record index in <code>records</code> to executed.
     */
    private void executeOpsTogether(@NonNull ArrayList<BackStackRecord> records,
            @NonNull ArrayList<Boolean> isRecordPop, int startIndex, int endIndex) {
        final boolean allowReordering = records.get(startIndex).mReorderingAllowed;
        boolean addToBackStack = false;
        if (mTmpAddedFragments == null) {
            mTmpAddedFragments = new ArrayList<>();
        } else {
            mTmpAddedFragments.clear();
        }
        mTmpAddedFragments.addAll(mFragmentStore.getFragments());
        Fragment oldPrimaryNav = getPrimaryNavigationFragment();
        for (int recordNum = startIndex; recordNum < endIndex; recordNum++) {
            final BackStackRecord record = records.get(recordNum);
            final boolean isPop = isRecordPop.get(recordNum);
            if (!isPop) {
                oldPrimaryNav = record.expandOps(mTmpAddedFragments, oldPrimaryNav);
            } else {
                oldPrimaryNav = record.trackAddedFragmentsInPop(mTmpAddedFragments, oldPrimaryNav);
            }
            addToBackStack = addToBackStack || record.mAddToBackStack;
        }
        mTmpAddedFragments.clear();

        if (!allowReordering) {
            FragmentTransition.startTransitions(this, records, isRecordPop, startIndex, endIndex,
                    false, mFragmentTransitionCallback);
        }
        executeOps(records, isRecordPop, startIndex, endIndex);

        int postponeIndex = endIndex;
        if (allowReordering) {
            ArraySet<Fragment> addedFragments = new ArraySet<>();
            addAddedFragments(addedFragments);
            postponeIndex = postponePostponableTransactions(records, isRecordPop,
                    startIndex, endIndex, addedFragments);
            makeRemovedFragmentsInvisible(addedFragments);
        }

        if (postponeIndex != startIndex && allowReordering) {
            // need to run something now
            FragmentTransition.startTransitions(this, records, isRecordPop, startIndex,
                    postponeIndex, true, mFragmentTransitionCallback);
            moveToState(mCurState, true);
        }

        for (int recordNum = startIndex; recordNum < endIndex; recordNum++) {
            final BackStackRecord record = records.get(recordNum);
            final boolean isPop = isRecordPop.get(recordNum);
            if (isPop && record.mIndex >= 0) {
                record.mIndex = -1;
            }
            record.runOnCommitRunnables();
        }
        if (addToBackStack) {
            reportBackStackChanged();
        }
    }

    /**
     * The main entry point for Fragment Transitions, this starts the transitions
     * set on the leaving Fragment's {@link Fragment#getExitTransition()}, the
     * entering Fragment's {@link Fragment#getEnterTransition()} and
     * {@link Fragment#getSharedElementEnterTransition()}. When popping,
     * the leaving Fragment's {@link Fragment#getReturnTransition()} and
     * {@link Fragment#getSharedElementReturnTransition()} and the entering
     * {@link Fragment#getReenterTransition()} will be run.
     * <p>
     * With reordered Fragment Transitions, all Views have been added to the
     * View hierarchy prior to calling this method. The incoming Fragment's Views
     * will be INVISIBLE. With ordered Fragment Transitions, this method
     * is called before any change has been made to the hierarchy. That means
     * that the added Fragments have not created their Views yet and the hierarchy
     * is unknown.
     *
     * @param fragmentManager The executing FragmentManager
     * @param records The list of transactions being executed.
     * @param isRecordPop For each transaction, whether it is a pop transaction or not.
     * @param startIndex The first index into records and isRecordPop to execute as
     *                   part of this transition.
     * @param endIndex One past the last index into records and isRecordPop to execute
     *                 as part of this transition.
     * @param isReordered true if this is a reordered transaction, meaning that the
     *                    Views of incoming fragments have been added. false if the
     *                    transaction has yet to be run and Views haven't been created.
     */
    static void startTransitions(FragmentManager fragmentManager,
            ArrayList<BackStackRecord> records, ArrayList<Boolean> isRecordPop,
            int startIndex, int endIndex, boolean isReordered, Callback callback) {
        if (fragmentManager.mCurState < Fragment.CREATED) {
            return;
        }

        SparseArray<FragmentContainerTransition> transitioningFragments =
                new SparseArray<>();
        for (int i = startIndex; i < endIndex; i++) {
            final BackStackRecord record = records.get(i);
            final boolean isPop = isRecordPop.get(i);
            if (isPop) {
                calculatePopFragments(record, transitioningFragments, isReordered);
            } else {
                calculateFragments(record, transitioningFragments, isReordered);
            }
        }

        if (transitioningFragments.size() != 0) {
            final View nonExistentView = new View(fragmentManager.mHost.getContext());
            final int numContainers = transitioningFragments.size();
            for (int i = 0; i < numContainers; i++) {
                int containerId = transitioningFragments.keyAt(i);
                ArrayMap<String, String> nameOverrides = calculateNameOverrides(containerId,
                        records, isRecordPop, startIndex, endIndex);

                FragmentContainerTransition containerTransition =
                        transitioningFragments.valueAt(i);

                if (isReordered) {
                    configureTransitionsReordered(fragmentManager, containerId,
                            containerTransition, nonExistentView, nameOverrides, callback);
                } else {
                    configureTransitionsOrdered(fragmentManager, containerId,
                            containerTransition, nonExistentView, nameOverrides, callback);
                }
            }
        }
    }

    /**
     * Run the operations in the BackStackRecords, either to push or pop.
     *
     * @param records The list of records whose operations should be run.
     * @param isRecordPop The direction that these records are being run.
     * @param startIndex The index of the first entry in records to run.
     * @param endIndex One past the index of the final entry in records to run.
     */
    private static void executeOps(@NonNull ArrayList<BackStackRecord> records,
            @NonNull ArrayList<Boolean> isRecordPop, int startIndex, int endIndex) {
        for (int i = startIndex; i < endIndex; i++) {
            final BackStackRecord record = records.get(i);
            final boolean isPop = isRecordPop.get(i);
            if (isPop) {
                record.bumpBackStackNesting(-1);
                // Only execute the add operations at the end of
                // all transactions.
                boolean moveToState = i == (endIndex - 1);
                record.executePopOps(moveToState);
            } else {
                record.bumpBackStackNesting(1);
                record.executeOps();
            }
        }
    }

```