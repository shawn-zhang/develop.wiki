

一、Socket系统调用

当在用户空间通过系统调用socket的时候， 最终调用到kernel的 socket方法中, 流程如下
```
SYSCALL_DEFINE3(socket, int, family, int, type, int, protocol)
|—> sock_create(family, type, protocol, &sock);
| |—> __sock_create(struct net *net, int family, int type, int protocol,struct socket **res, int kern)
| | |—> security_socket_create(family, type, protocol, kern);      // 通过SELINUX对socket的创建进行权限检查
| | |—> sock = sock_alloc();                                       // 构造socket
| | | |—> inode = new_inode_pseudo(sock_mnt->mnt_sb);              // 通过socket挂载的文件系统创建inode， 详细解释 [1]
|—> sock_map_fd(sock, flags & (O_CLOEXEC | O_NONBLOCK));


```

[1]. sock_mnt 的过程。

1. GSO大小的计算， 也就是每个SKB最大大小的计算

```
static int tcp_send_mss(struct sock *sk, int *size_goal, int flags)
{
	int mss_now;

	mss_now = tcp_current_mss(sk);
	*size_goal = tcp_xmit_size_goal(sk, mss_now, !(flags & MSG_OOB));

	return mss_now;
}

static unsigned int tcp_xmit_size_goal(struct sock *sk, u32 mss_now,
				       int large_allowed)
{
	struct tcp_sock *tp = tcp_sk(sk);
	u32 new_size_goal, size_goal;

	if (!large_allowed || !sk_can_gso(sk))
		return mss_now;

	/* Note : tcp_tso_autosize() will eventually split this later */
	new_size_goal = sk->sk_gso_max_size - 1 - MAX_TCP_HEADER;
	new_size_goal = tcp_bound_to_half_wnd(tp, new_size_goal);

	/* We try hard to avoid divides here */
	size_goal = tp->gso_segs * mss_now;
	if (unlikely(new_size_goal < size_goal ||
		     new_size_goal >= size_goal + mss_now)) {
		tp->gso_segs = min_t(u16, new_size_goal / mss_now,
				     sk->sk_gso_max_segs);
		size_goal = tp->gso_segs * mss_now;
	}

	return max(size_goal, mss_now);
}

static inline int tcp_bound_to_half_wnd(struct tcp_sock *tp, int pktsize)
{
	int cutoff;

	/* When peer uses tiny windows, there is no use in packetizing
	 * to sub-MSS pieces for the sake of SWS or making sure there
	 * are enough packets in the pipe for fast recovery.
	 *
	 * On the other hand, for extremely large MSS devices, handling
	 * smaller than MSS windows in this way does make sense.
	 */
	if (tp->max_window >= 512)
		cutoff = (tp->max_window >> 1);
	else
		cutoff = tp->max_window;

	if (cutoff && pktsize > cutoff)
		return max_t(int, cutoff, 68U - tp->tcp_header_len);
	else
		return pktsize;
}

```
通过上面的方法可以看到， size_goal也就是GSO片的大小， size_goal的值决定与tp->max_window, 这个值是接收窗口的大小， 因此GSO的片大小会随着接收端window的增大而增大，max_window会记录整个通讯过程中，接收到的最大的window的大小。


2. 这个方法是用于判断当前这个SKB是否需要defer发送， 当cong_win < send_win && cong_win <= skb->len的时候， 也就代表了cwnd_limited，发送窗口受到限制了，发送窗口大小不够了， 需要增加申请的时候， 当前skb需要defer发送。


```
static bool tcp_tso_should_defer(struct sock *sk, struct sk_buff *skb,
				 bool *is_cwnd_limited, u32 max_segs)
{

    ...

	/* Ok, it looks like it is advisable to defer. */

	if (cong_win < send_win && cong_win <= skb->len)
		*is_cwnd_limited = true;

	return true;

send_now:
	return false;
}
```

