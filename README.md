# partition-list
partition list
class Solution(object):
    def partition(self, head, x):
        less = ListNode(0)
        greater = ListNode(0)
        l = less
        g = greater
        cur = head
        while cur:
            if cur.val < x:
                l.next = cur
                l = l.next
            else:
                g.next = cur
                g = g.next
            cur = cur.next
        g.next = None
        l.next = greater.next
        return less.next